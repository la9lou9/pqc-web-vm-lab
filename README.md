# PQC Web VM Lab — Ansible Edition

VM-based lab for measuring the operational impact of post-quantum/hybrid TLS on a web infrastructure.

The lab compares:

- **Baseline web server**: normal Nginx HTTPS
- **Hybrid web server**: OQS-enabled Nginx endpoint using hybrid TLS from the OpenQuantumSafe demo image
- **ELK observability**: Elasticsearch + Kibana
- **Beats telemetry**: Filebeat + Metricbeat on the monitored VMs
- **Client/load generator**: traffic scripts that collect CSV measurements such as `time_appconnect` and `time_total`

---

## Architecture

| VM | IP | Role |
|---|---:|---|
| `elk` | `192.168.56.10` | Elasticsearch + Kibana |
| `baseline` | `192.168.56.20` | Classical HTTPS Nginx |
| `hybrid` | `192.168.56.30` | OQS/hybrid TLS Nginx service |
| `client` | `192.168.56.40` | Test runner + OQS curl client |

Traffic flow:

```text
client VM ── HTTPS ──> baseline VM ── Filebeat/Metricbeat ──> elk VM
client VM ── hybrid TLS ──> hybrid VM ── Filebeat/Metricbeat ──> elk VM
```

---

## Requirements on the host

On Fedora:

```bash
sudo dnf install -y vagrant VirtualBox ansible make unzip
```

You also need the VirtualBox kernel modules working.

---

## Quick start

```bash
unzip pqc-web-vm-ansible-lab.zip
cd pqc-web-vm-ansible-lab
make up
make provision
make verify
```

Open Kibana:

```text
http://192.168.56.10:5601
```

---

## Run experiments

Baseline only:

```bash
make baseline
```

Hybrid only:

```bash
make hybrid
```

Both at the same time:

```bash
make both
```

Summarize CSV results:

```bash
make summarize
```

Copy results from the client VM to the host:

```bash
make pull-results
```

Results are copied to:

```text
./results/
```

---

## Custom test duration/concurrency

From the host:

```bash
vagrant ssh client -c 'sudo /opt/pqc-lab/run-experiment.sh baseline 3600 5 1'
vagrant ssh client -c 'sudo /opt/pqc-lab/run-experiment.sh hybrid 3600 5 1'
```

Arguments:

```text
run-experiment.sh <baseline|hybrid> <duration_seconds> <concurrency> <pause_seconds>
```

Example:

```bash
sudo /opt/pqc-lab/run-experiment.sh hybrid 300 5 1
```

---

## Important Kibana fields

Filebeat events include these fields:

```text
server.mode: baseline
server.mode: hybrid
service.name: baseline-nginx
service.name: hybrid-oqs-nginx
```

Recommended Kibana filters:

Baseline logs:

```text
server.mode : "baseline"
```

Hybrid logs:

```text
server.mode : "hybrid"
```

Metricbeat host metrics can be separated by:

```text
host.name : "baseline"
host.name : "hybrid"
```

---

## Dashboard import

Place exported Kibana `.ndjson` files here:

```text
kibana/exports/
```

Then run:

```bash
make import-dashboards
```

During provisioning, the ELK role also attempts to import any NDJSON dashboards found in `kibana/exports/`.

---

## Why this design

The project description asks for a web-infrastructure experiment, not only a crypto microbenchmark:

- simulate secured web traffic
- compare classical TLS and hybrid PQC TLS
- measure handshake latency
- observe CPU/memory/logs in real time with ELK

Therefore, the main experiment is based on real HTTP/TLS endpoints instead of only timing cryptographic algorithms in isolation.

---

## Notes about the hybrid server

For reliability, the hybrid VM runs the official OpenQuantumSafe Nginx demo image inside a dedicated VM.

This keeps the **infrastructure VM-based** while avoiding a long and fragile source build of OpenSSL + OQS Provider + Nginx during every demo setup.

The client VM uses `openquantumsafe/curl` to force a hybrid group such as:

```text
X25519MLKEM768
```

The verification script prints the negotiated TLS line when available.

---

## Destroy lab

```bash
make destroy
```
