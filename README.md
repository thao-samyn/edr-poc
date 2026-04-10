# edr-poc

Research and experimentation repository for the EDR project.  
This repo contains all Proof of Concepts produced during the design phase, prior to the production implementation.

## Repository Structure

```
edr-poc/
├── ebpf/               # eBPF PoCs (network, syscall, etc.)
├── ml-dp/              # Machine learning PoCs
│   ├── eda/            # Exploratory Data Analysis notebooks
│   └── inference/      # ONNX inference testing
├── comms/              # Communication PoCs (gRPC, protobuf, mTLS)
├── sandbox/            # Sandbox PoCs (container, namespaces, seccomp)
└── README.md
```

## Branch Strategy

```
main                        # Stable, reviewed and documented PoCs
└── dev                     # Integration branch
    ├── poc/ebpf-<name>     # eBPF PoCs
    ├── poc/ml-<name>       # ML / Data science PoCs
    ├── poc/comms-<name>    # Communication PoCs
    └── poc/sandbox-<name>  # Sandbox PoCs
```

### Rules

- `main` — merge via PR, requires lead review. Production-ready PoCs only.
- `dev` — merge via PR, open to all contributors. Integration and validation.
- `poc/*` — individual working branches, one branch per PoC.

### Workflow

```bash
# Start a new PoC
git checkout dev
git checkout -b poc/<category>-<name>

# Example
git checkout -b poc/ebpf-network-trace
git checkout -b poc/ml-eda-cicids17
git checkout -b poc/comms-grpc
git checkout -b poc/sandbox-container

# Once ready, open a PR → dev
# Once dev is stable, lead opens a PR → main
```

### Branch naming convention

| Prefix | Category |
|---|---|
| `poc/ebpf-` | eBPF PoCs |
| `poc/ml-` | ML / Data science PoCs |
| `poc/comms-` | Communication PoCs |
| `poc/sandbox-` | Sandbox PoCs |
| `fix/` | Bug fix on an existing PoC |

## Team

| Role | Scope |
|---|---|
| Lead | Reviews and merges to `main`, contributes to all categories |
| eBPF developer | Works on `poc/ebpf-*` branches |
| EDA developer | Works on `poc/ml-*` branches |