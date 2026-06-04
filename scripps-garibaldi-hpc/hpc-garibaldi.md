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
__By default, use this method unless specified otherwise.__ </br>
(In the step below, use '1234' as example port number, it can be changed to others.) </br>
**Step 1:** Create `setup_jupyter.sh` on the login node:

```bash
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --partition=highmem
#SBATCH --mem=100GB
#SBATCH --time=24:00:00

cd $SLURM_SUBMIT_DIR
module purge
module load python
ssh -N -f -R 1234:localhost:1234 username@login00-adm
jupyter-lab --no-browser --port=1234
```

Adjust CPUs, memory, and time as needed. </br>
By default, partition is shared. When program has gpu acceleration, can change it to gpu. Make sure to pair enough cpus (10-20) to ensure the speed for dataloading. When large memory is needed for the job (>200GB), can select highmem as partition.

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
Sometimes the previous session is not end, it shows the port is in use. In that case, do
```bash
lsof -i:1234|awk 'NR==2{print $2}'
```
to show the id. Then
```bash
kill -3 [id]
```
Then run the forwarding command again. </br>
</br>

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

## Python Environment Management in JupyterLab

Python and Pytorch module all have many pre-installed packages.

### Rules to follow before proceed
1. For using jupyter-Lab, always load default python module
2. Never install new module or new tools by yourself. If any module or tools are needed, list them out and let the user know
3. If any python package is missing, don't install it yourself, let the user know.
4. When user clearly ask for installing packages, install it in a virtual env so that it doesn't create version control problem.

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


## Contact

- HPC support: **hpc@scripps.edu** or **it@scripps.edu**
- Guide originally created by: Arpita Joshi (ajoshi@scripps.edu)
