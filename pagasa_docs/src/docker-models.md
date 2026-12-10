# Running SFINCS / HurryWave containers from a containerised CoSMoS

## Why this was needed (December 2026)

CoSMoS now runs inside the `cosmos-pagasa-model` container, which the API
starts through the Docker socket. With `sfincs_docker = true` and
`hurrywave_docker = true` in `config.toml`, the model simulations themselves
must start as **sibling containers** (for example `rsderamos/hurrywave-gpu:quadtree`).
This is sometimes called "Docker-out-of-Docker". The old code could not do
this:

1. Inside the container `platform.system()` returns `"Linux"`. The Linux
   branch that writes `run_simulation.sh` **ignored** `*_docker` and always
   called a native binary at `executables.*_path`, which is a Windows path.
2. The Docker branch existed only for Windows (`run_simulation.bat`). It used
   `%cd%` (cmd syntax) and `docker run -it`, which fails without a TTY.
3. With the host's Docker socket mounted, the **host** daemon resolves
   `docker run -v <src>:/data`. `<src>` must therefore be a host path, not a
   path inside the CoSMoS container.
4. Job folders live in the cycle folder under `COSMOS_MAIN_PATH`. The default
   is `/app/cosmos/run_folder`, which is baked into the image and not
   bind-mounted, so a sibling container can never see the model input.
5. The runners started the script with `os.system("source ./run_simulation.sh")`.
   `os.system` uses `/bin/sh`, which is `dash` on Debian/Ubuntu images and has
   no `source` builtin.

## How it works now

```text
host daemon ──bind──> <data_dir_host>  ==  /data (model container)
                                             └─ run_folder/scenarios/<s>/<cycle>/models/<m>/  (job dir)
model container: run_simulation.sh
   HOST_DIR = $PWD with /data replaced by <data_dir_host>
   docker run --rm -v "$HOST_DIR":/data <hurrywave image>   (sibling container)
```

The API launcher passes two environment variables to the model container:

| Variable | Value | Source |
|---|---|---|
| `COSMOS_CONTAINER_ROOT` | `/data` | `paths.data_dir` in `system.json` |
| `COSMOS_HOST_ROOT` | e.g. `D:/rsderamos/.../data` | `paths.data_dir_host`, backslashes turned into `/` |

`run_simulation.sh` turns the current folder into a host path at **run time**
(using `$PWD`), so ensemble members also work: the runner `chdir`s into each
member folder before it calls the script.

## Change reference

### `CoSMoS/src/cosmos/hurrywave.py` and `sfincs.py`

In `pre_process()`, the Linux branch now honours `hurrywave_docker` /
`sfincs_docker`. For SFINCS the existing `not bathtub` rule also applies:
bathtub models still run the native binary. The generated script is:

```bash
#!/bin/bash
HOST_DIR="$PWD"
if [ -n "$COSMOS_CONTAINER_ROOT" ] && [ -n "$COSMOS_HOST_ROOT" ]; then
  HOST_DIR="${PWD/#${COSMOS_CONTAINER_ROOT}/${COSMOS_HOST_ROOT}}"
fi
docker run --rm --pull missing --gpus all -v "$HOST_DIR":/data <image>
```

- SFINCS also passes `-e OMP_NUM_THREADS=<n>`.
- If the two variables are unset, `$PWD` is used unchanged. That is correct
  when CoSMoS runs directly on a Linux host.
- `--pull missing` replaces the old separate `docker pull` on every run.
  The image is pulled only if it is not present locally.
- With `*_docker = false` the old native-binary script is written, unchanged.
- The Windows `.bat` branch is unchanged.

### `CoSMoS/src/cosmos/run_hurrywave.py` and `run_sfincs.py`

The non-Windows run string changed from `source ./run_simulation.sh` to
`bash ./run_simulation.sh`.

### `docker_projects/docker_cosmos_pagasa/app/services/model/Dockerfile`

Added the Docker CLI. Before, only the Python `docker` SDK was installed:

```dockerfile
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
```

### `docker_projects/docker_cosmos_pagasa/app/services/api/src/launcher.py`

- Adds `COSMOS_CONTAINER_ROOT` and `COSMOS_HOST_ROOT` to the model container's
  environment.
- Sets `COSMOS_MAIN_PATH` when `model_container.cosmos_main_path` is
  configured.

### `docker_projects/docker_cosmos_pagasa/app/shared/config.py`

New optional `ModelContainerConfig.cosmos_main_path` setting. It must lie
under `paths.data_dir`, e.g. `/data/run_folder`.

## Setup

1. **Move the run folder onto the data bind mount.** Copy
   `configuration/` and `scenarios/` to `<data_dir_host>/run_folder`.
2. **Point the job container at it** in `config/system.json`:

    ```json
    "model_container": {
      "image": "cosmos-pagasa-model:latest",
      "mount_docker_socket": true,
      "cosmos_main_path": "/data/run_folder"
    }
    ```

3. **Use container paths in `config.toml`.** `model_database.path`,
   `meteo_database.path`, etc. must be paths under `/data` as seen *inside*
   the model container, not `D:\...` paths.
4. **Enable Docker for the models** in `config.toml`:

    ```toml
    [executables]
    sfincs_docker_image    = "rsderamos/sfincs-gpu"
    hurrywave_docker_image = "rsderamos/hurrywave-gpu:quadtree"

    [run]
    sfincs_docker    = true
    hurrywave_docker = true
    ```

5. **Rebuild** with `docker compose build`. CoSMoS is copied into the image
   with `pip install` (not editable), so every source change needs a rebuild.

## Verifying

1. In a running model container, `docker run --rm hello-world` should
   succeed. This confirms that the socket and the CLI work.
2. After pre-processing, a HurryWave job folder's `run_simulation.sh` should
   contain the `docker run ... -v "$HOST_DIR":/data` line.
3. While the model runs, `docker ps` on the host should show the
   HurryWave/SFINCS container next to `cosmos-run-<run_id>`.
4. `hurrywave_his.nc` / `hurrywave_map.nc` (or `sfincs_*.nc`) should appear
   in the job folder on the host, and `move()` should move them into the
   model's `output/` folder.

## Caveats

!!! warning "Host paths on Docker Desktop (Windows)"
    `paths.data_dir_host` must be a path the Docker Desktop daemon accepts,
    e.g. `D:/rsderamos/Operational_06_18_2026/docker_projects/docker_cosmos_pagasa/data`.
    The launcher already converts backslashes to `/` for `COSMOS_HOST_ROOT`.

!!! warning "GPU"
    `--gpus all` is always passed. On Docker Desktop this needs the WSL2
    backend and the NVIDIA driver. On a machine without a GPU, `docker run`
    fails. Remove the flag in `hurrywave.py` / `sfincs.py` if a CPU-only
    image is used.

!!! note "Job folder must stay under `/data`"
    The path translation only replaces the `/data` prefix. Any job folder
    outside `paths.data_dir` keeps its container path, and the sibling
    container gets an empty or wrong mount.
