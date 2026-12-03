# Research HPC Cluster

A small, self-contained high-performance computing (HPC) cluster for research teaching and modest research workloads. Researchers log in through a web portal or SSH, submit jobs to a scheduler, and run common science software without managing any infrastructure themselves.

## Aim of the project

- Give researchers and students a shared computing resource with a single login, a shared home folder and a fair job queue.
- Lower the barrier to entry: everything needed (Jupyter, VS Code, RStudio, a Linux desktop and science tools) is available in the browser.
- Make the cluster reproducible and operable by a small team, with monitoring and usage-based billing built in.
- Serve as a miniature, realistic model of a production HPC environment for learning and experimentation.

## Architecture

Two head nodes share the services, and compute nodes only run jobs. Everyone enters through head02. head01 runs the core services.

```mermaid
flowchart TB
  U[Researchers: browser HTTPS or SSH] -->|443 / 22| H2
  subgraph H2[head02: portal and login]
    OOD[Open OnDemand + Dex]
    BILL[Billing service and app]
    BK[Slurm backup controller]
    SSH[SSH login node]
  end
  subgraph H1[head01: core services]
    SL[Slurm controller + slurmdbd]
    IPA[FreeIPA]
    NFS[NFS server]
    MON[Prometheus + Grafana]
  end
  PS[(Paystack, external)] <-->|HTTPS API| BILL
  H2 <--> H1
  H1 -->|jobs, NFS, metrics| C[Compute nodes: slurmd, MPI, science apps, node_exporter]
  H2 -->|app sessions via /rnode proxy| C
```

### Nodes

| Node | Role |
|---|---|
| head01 | Slurm primary controller and accounting database, FreeIPA (accounts), NFS file server, time server, Prometheus and Grafana |
| head02 | Open OnDemand web portal and login, SSH login node, Slurm backup controller, billing service |
| c01, c02, c03 | Compute nodes: run jobs, MPI, and portal apps |

The current system has 2 head nodes and 3 compute nodes (30 cores). The design scales to more heads and compute nodes.

### Components

| Layer | Component | Purpose |
|---|---|---|
| Operating system | AlmaLinux 9 with OpenHPC 3 | Base platform and HPC software stack |
| Scheduler | Slurm, with a backup controller and accounting database | Job queue, limits, usage records |
| Identity | FreeIPA | One username and password across portal, SSH and all nodes |
| Storage | NFS | Shared `/home` and shared software tree |
| Parallel computing | Open MPI and MPICH | Multi-node jobs |
| Web portal | Open OnDemand | Files, jobs, and interactive apps in the browser |
| Software | Lmod modules, micromamba environments, Apptainer | Science environments and containers |
| Monitoring | Prometheus and Grafana | Node and Slurm metrics, dashboards |
| Billing | Paystack integration | Prepaid credit and postpaid monthly invoices |

### What users get

- **Web portal:** JupyterLab, VS Code, RStudio, a full Linux desktop, and desktop science apps (ParaView, QGIS, PyMOL, IGV, Octave, Gmsh).
- **Command line:** SSH login, Slurm batch and interactive jobs, software modules.
- **Shared files:** the same home folder on every node.

### Design choices

- Two Slurm controllers, so the queue survives the loss of head01.
- Compute nodes fetch their Slurm configuration from the controllers (configless), so it is edited in one place.
- Interactive apps run on compute nodes and are proxied through the portal, so users never connect to compute nodes directly.
- Admin powers come from a single group, `hpcadmins`, covering accounts, sudo and Slurm.

### Known limits

- Single points of failure: the portal on head02, and FreeIPA and NFS on head01.
- Ethernet only, so large tightly-coupled MPI jobs will be slow.
- No GPUs yet.

## Status

Built and validated (52/52 acceptance checks). Monitoring and billing are written and tested, but not yet installed on the live cluster.

Full details, including build and operations instructions, are in `Research_HPC_Cluster_Documentation.md`.
