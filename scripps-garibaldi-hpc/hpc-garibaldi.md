# Scripps HPC (Garibaldi) Cluster Guide

This skill provides guidance for using the Scripps Research Institute HPC cluster (Garibaldi). Use it to answer questions about connecting, running jobs, launching JupyterLab, managing Python environments, and transferring files.

---

## Network Access

- On-site networks (TSRI, eduroam): direct access to `intranet.scripps.edu`.
- **Remote**: must connect via **Cisco AnyConnect VPN** first. Download from `intranet.scripps.edu` (search "VPN" and follow OS-specific instructions).

---

## Getting an HPC Account

Email **hpc@scripps.edu** or **it@scripps.edu** to request an account. Your username is the portion of your email before `@scripps.edu`.

---

## SSH Access (Login Nodes)

```bash
ssh username@login00.scripps.edu
# other login nodes: login01, login02, ...
```

> **Do NOT run compute-intensive jobs on login nodes.** Submit jobs to compute nodes via SLURM.

---

## JupyterLab / JupyterHub

### Method 1 — JupyterHub Web UI (Easiest)

1. Navigate to **https://hpcweb01.scripps.edu:8000/**
2. Log in with your HPC credentials.
3. Choose CPU/memory (sessions last 24 hours).
4. Available kernels include multiple Python and R versions.
5. To open a terminal: use the Launcher in JupyterLab.
6. To release resources: **File → Hub Control Panel → Stop Server**

> No need to SSH first. Works as long as you are on Scripps Wi-Fi or VPN.

---

### Method 2 — Interactive Job + Manual Port Forwarding

Use two local terminals.

**Terminal 1** (on HPC):

```bash
# Step 1: SSH to login node and request a compute node
ssh username@login00.scripps.edu
srun --ntasks=1 --cpus-per-task=1 --mem=100gb --pty bash -i
# Now on compute node, e.g. nodea1228

# Step 2: Forward port from compute node back to login node
ssh -N -f -R 1234:localhost:1234 username@login00-adm

# Step 3: Load Python and start JupyterLab
module purge
module load python/3.11.4
jupyter-lab --no-browser --port=1234
# Copy one of the printed URLs for use in Step 4
```

**Terminal 2** (local machine, no HPC login):

```bash
# Forward local port to login node
ssh -N -f -L localhost:1234:localhost:1234 username@login00.scripps.edu
```

Then paste the URL from Terminal 1 into your browser.

**To stop:** Ctrl-C in Terminal 1 to kill JupyterLab, then `exit` to release the compute node.

**Killing a background port-forward** (replace `1234` with your port):

```bash
ps -o pid,cmd | grep ssh | grep "1234"
kill -QUIT <pid>
# Or one-liner:
ps -o pid,cmd | grep ssh | grep "1234" | awk '{print $2}' | xargs kill
```

> This method is sensitive to VPN drops. Use Method 3 for a more stable connection.

---

### Method 3 — SLURM Batch Job (Most Stable)

**Step 1:** Create `setup_jupyter.sh` on the login node:

```bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=100GB
#SBATCH --time=24:00:00

cd $SLURM_SUBMIT_DIR
module purge
module load python/3.11.4
ssh -N -f -R 1234:localhost:1234 username@login00-adm
jupyter-lab --no-browser --port=1234
```

Adjust CPUs, memory, and time as needed.

**Step 2:** Submit the job:

```bash
sbatch setup_jupyter.sh
```

**Step 3:** Monitor job status:

```bash
squeue -u username                  # check status (R = running)
squeue --start -j <job_id>          # estimated start time
```

**Step 4:** Once running, find the JupyterLab URL in the SLURM output file:

```bash
grep "1234" slurm*
```

**Step 5:** On your local machine, set up port forwarding:

```bash
ssh -N -f -L localhost:1234:localhost:1234 username@login00.scripps.edu
```

If the page doesn't load, also run this on the login node (replace node name from `squeue`):

```bash
ssh -N -f -L localhost:1234:localhost:1234 username@nodea1228
```

**Step 6:** Paste the URL from the SLURM output into your browser.

**To cancel the job early:**

```bash
scancel <job_id>
```

> VPN reconnection just requires re-running the local port-forward — kernel state is preserved. Clean up slurm output files after the job to avoid duplicates.

---

## Useful SLURM Commands

| Command | Purpose |
|---|---|
| `squeue -u username` | List your active jobs |
| `squeue --start -j <job_id>` | Estimated start time |
| `scancel <job_id>` | Cancel a job |
| `sbatch script.sh` | Submit a batch job |
| `srun --ntasks=1 --cpus-per-task=1 --mem=100gb --pty bash -i` | Start interactive session |

---

## Python Environment Management in JupyterLab

Pre-installed packages in the Python modules include: numpy, pandas, sklearn, matplotlib, seaborn, altair, scanpy, anndata, and more. Check with `!pip list` in a notebook.

### Install a package for the current session

```python
!pip install <package_name>
```

### Create a persistent custom kernel (venv)

From a JupyterLab terminal:

```bash
python -m venv ~/my_env                       # create venv
source ~/my_env/bin/activate                  # activate
pip install <packages>                        # install what you need
python -m ipykernel install --user --name=my_kernel  # register kernel
```

Wait a few minutes, then verify:

```bash
jupyter kernelspec list
```

### Install packages into a venv from inside a notebook

```python
import sys
!{sys.executable} -m pip install <package>
```

### Kernel PATH configuration (`kernel.json`)

Located at `~/.local/share/jupyter/kernels/<kernel_name>/kernel.json`. Edit to set custom `PATH`, `LD_LIBRARY_PATH`, and `PYTHONPATH` environment variables matching your module environment (find current values with `env | grep PATH`).

---

## Module Notes

| Package | Required Module |
|---|---|
| `scanpy` | `python/3.11.4` (Python 3.11 kernel) |
| `scvi` | `pytorch/1.11.1py38-cuda` (Python 3.8) |

```bash
module purge                    # unload all modules
module load python/3.11.4       # load specific version
module load python/3.8.3        # older version if needed
```

---

## File Transfer

### rsync — local to remote

```bash
rsync -a ~/dir1 username@login00.scripps.edu:/gpfs/dir2
```

### rsync — remote to local (with progress)

```bash
rsync -chavzP --stats username@login00.scripps.edu:/gpfs/file ~/
```

---

## Tips & Tricks

- **Flaky SSH?** Try `mosh` (mobile shell) — more resilient to network changes.
- **Avoid losing work between office/home?** Use `screen`:
  - `screen` — open new session
  - `Ctrl-A D` — detach (leave running in background)
  - `screen -r` — reattach
- **Check if you're still on a compute node:** run `squeue -u username` at the login node to see active jobs.
- **File management:** use `sftp` or `rsync` to sync between local and HPC.

---

## Contact

- HPC support: **hpc@scripps.edu** or **it@scripps.edu**
- Guide originally created by: Arpita Joshi (ajoshi@scripps.edu)
