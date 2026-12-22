# Ensemble members ran with the deterministic spiderweb

## Why this was needed (December 2026)

In cycle `probabilistic/20131103_12z` (Haiyan, synthetic DeMaria track
ensemble), every ensemble member was forced with the **deterministic** storm
and not with its own perturbed track. The MD5 hashes show it:

| File | MD5 |
|---|---|
| `track/storm.spw` (deterministic) | `d5f89c60…` |
| `models/sfincs_leyte_01_ensemble/base_input/sfincs.spw` | `d5f89c60…` |
| `models/sfincs_leyte_01_ensemble/00000 … 00009/sfincs.spw` | **all** `d5f89c60…` |
| `models/hurrywave_philippines_qtr_ensemble/<member>/hurrywave.spw` | `d5f89c60…` |
| `track_ensemble/spw/ensemble00003.spw` (perturbed) | `ee71419f…`, **never used** |

The track ensemble itself was generated correctly, but no member received its
own spiderweb. So the ensemble had **zero spread** from track and intensity
uncertainty. Every SFINCS and HurryWave `_ensemble` model was affected.

### Cause

All paths below are relative to `CoSMoS/src/cosmos/`.

1. **The orchestrator puts `storm.spw` into every ensemble job.** In
   `sfincs.py` (line 331) and `hurrywave.py` (line 126):

    ```python
    if self.meteo_spiderweb or self.meteo_track and not self.ensemble:
    ```

    Python reads this as `meteo_spiderweb or (meteo_track and not ensemble)`.
    `meteo.py` always sets `meteo_spiderweb = "storm.spw"`, so the block also
    runs for `_ensemble` models and copies `storm.spw` to `<job>/sfincs.spw`.
    `Model.submit()` then moves it into `<job>/base_input/`. Finally, the
    runner's `prepare_single()` copies `../base_input/*.*` into **every**
    member folder.

2. **The step that replaced it was deleted upstream.** Before upstream
   commit `ace0979` (Deltares, 2026-06-18, "Add per-member meteo ensemble
   support"), `prepare_single()` in `run_sfincs.py` / `run_hurrywave.py`
   copied `ensemble<member>.spw` over that file right after the `base_input`
   copy. That commit removed the local copy, on the assumption that
   `Model.write_meteo_input_files()` had already staged the member spiderweb.
   That staging only happens in **per-member gridded meteo** mode, and even
   there the `base_input` copy overwrites it with `storm.spw`.

3. **The file names differ by producer.** `cht_cyclones` writes
   `ensemble00003.spw` (no underscore) for synthetic and cyc-file ensembles.
   The per-member meteo flow (`track_ensemble._generate_per_member_ensemble`)
   writes `ensemble_<member>.spw` (with an underscore).

The fork inherited `ace0979` in its initial commit. None of the PAGASA commits
caused the bug.

## How it works now

Commit `76f6edc` puts the deleted block back into `prepare_single()` in both
runners, with one fallback for the underscore name. The block runs **after**
the `base_input` copy, so the member's own file overwrites `storm.spw`.

```python
# Copy spiderweb file. This must run AFTER the base_input copy above.
if config["ensemble"]:
    print("Copying spiderweb file ...")
    if config["run_mode"] == "cloud":
        ...  # download <scenario>/track_ensemble/spw/ensemble<member>.spw
    else:
        # Synthetic / cyc-file ensembles (cht_cyclones) write
        # ensemble<member>.spw; per-member meteo ensembles write
        # ensemble_<member>.spw.
        fname0 = os.path.join(config["spw_path"], "ensemble" + member + ".spw")
        if not os.path.exists(fname0):
            fname0 = os.path.join(config["spw_path"], "ensemble_" + member + ".spw")
        fo.copy_file(fname0, "sfincs.spw")   # hurrywave.spw in run_hurrywave.py
```

`config["spw_path"]` is `<cycle>/track_ensemble/spw`. `Model.write_config_yml()`
already writes it for every ensemble model.

### What each ensemble mode gets

| Ensemble mode | Gridded meteo per member | Member spiderweb before | Member spiderweb after |
|---|---|---|---|
| Synthetic DeMaria (e.g. Haiyan run) | none | `storm.spw` (wrong) | `ensemble<member>.spw` |
| cyc files from the meteo database | none | `storm.spw` (wrong) | `<cyc name>.spw` |
| Per-member meteo, with track | `sfincs_wind.nc` etc., unchanged | `storm.spw` (wrong) | `ensemble_<member>.spw` |
| Per-member meteo, track-less | unchanged | none | none (nothing to copy) |

The fix changes only **which `.spw` file lands in the member folder**:

- It does not copy, rename or delete the gridded files (`sfincs_wind.nc`,
  `sfincs_barometric_pressure.nc`, `sfincs_precipitation.nc`,
  `hurrywave_wind.nc`).
- `sfincs.inp` / `hurrywave.inp` are unchanged (`spwfile`, `baro`,
  `usespwprecip`, `utmzone`).
- Deterministic models still get `storm.spw`, exactly as before.

In **per-member meteo with track** mode, the member folder holds the
spiderweb and the gridded data side by side. `sfincs.inp` references both
(`netamuamvfile`, `netampfile` and `spwfile`). The spiderweb is built from the
member's own `<member>.cyc` track plus a wind field computed from that
member's gridded data. Now both come from the same member. Before the fix, the
member's gridded data was paired with the deterministic spiderweb.

### Why the fix is in the runner and not in `write_meteo_input_files`

- `Model.write_meteo_input_files()` is only called when the model uses
  gridded meteo, and it returns early when there is no `meteo_dataset`.
  Synthetic and cyc-file ensembles (such as the Haiyan run) never reach it.
- It runs during pre-process, **before** the runner. Anything it stages is
  overwritten by the runner's `../base_input/*.*` copy.

Fixing it there would also mean changing the `sfincs.py` / `hurrywave.py`
condition so that `storm.spw` no longer reaches `base_input`. That touches
about five files and the `sfincs.inp` logic. The runner fix runs last, so it
wins in every mode.

## Verify

Re-run the cycle after deleting `<cycle>/job_list/*ensemble*` and the
`models/*_ensemble` folders. Then, from the cycle folder:

```bash
md5sum track_ensemble/spw/ensemble000*.spw
md5sum models/sfincs_leyte_01_ensemble/000*/sfincs.spw
md5sum models/hurrywave_philippines_qtr_ensemble/000*/hurrywave.spw
```

- Each member's hash equals its own `ensembleNNNNN.spw`. Only member `00000`
  (the unperturbed member) may equal `track/storm.spw`.
- Each member's log shows `Copying spiderweb file ...` and no
  `... does not exist`.
- `point_zs` max in `<member>/sfincs_his.nc` differs between members.
- The deterministic `models/<model>/input/sfincs.spw` is unchanged.
- The gridded `.nc` files in member folders have the same hashes as before.

## Deploy

The model image installs CoSMoS from GitHub `main`
(`app/services/model/requirements-private.txt`), not from the local checkout.
After the commit is on `main`, rebuild with fresh private dependencies:

```bash
docker compose build --build-arg PRIVATE_DEPS_REV=<timestamp> model
```

## Caveats

!!! warning "Cloud run mode"
    In `run_mode = "cloud"` the runner only downloads
    `track_ensemble/spw/ensemble<member>.spw` (the pre-`ace0979` name). This
    is correct for synthetic and cyc-file ensembles. Per-member meteo runs
    with a track (`ensemble_<member>.spw`) will not find their file in cloud
    mode. The download error is printed and the member keeps `storm.spw`.

!!! note "`storm.spw` still reaches `base_input`"
    The orchestrator still copies `storm.spw` into ensemble jobs (the
    condition in `sfincs.py` / `hurrywave.py` was left alone on purpose,
    because changing it would change `sfincs.inp` for ensemble runs). The
    runner overwrites it in every member, so it is harmless. A member with
    **no** spiderweb of its own keeps it: see "Mixed tracks" on the
    [Running & verifying](running.md) page.

!!! note "Upstream"
    Deltares' CoSMoS `main` has the same regression. It is worth reporting
    upstream.
