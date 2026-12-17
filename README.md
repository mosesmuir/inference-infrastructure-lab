# Inference Infrastructure Lab

How quickly can a small language model answer a request on a CPU-only RHEL 9 virtual machine? What happens to latency and memory use when a second request arrives?

I'm starting with one VM, one model and one local endpoint. The goal is to measure when the existing hardware is enough and where it starts to struggle.

**Status** — Planning the first run. No benchmark results yet.

## Target environment

| Layer | Initial configuration |
| --- | --- |
| Compute | Intel Core i7 host, VMware Fusion, CPU only |
| Guest | RHEL 9 with SELinux enforcing |
| Runtime | Rootless Podman |
| Inference | llama.cpp serving a quantized GGUF model |
| API | OpenAI-compatible chat completions on the VM's loopback interface |

## First experiment

1. Record the VM's vCPU count, available memory, CPU flags and software versions.
2. Select a model that fits in guest memory. Record its source, license, quantization and SHA-256 checksum alongside the container image digest.
3. Start the server and verify that a streaming request to `/v1/chat/completions` returns a complete response.
4. Measure startup time separately. After warm-up, run 20 requests sequentially, then 20 in pairs. Keep the prompt, output limit, context size and server settings fixed.
5. Compare median time to first token, total output tokens per second, peak container memory and failed requests. Publish the raw timings and exact commands alongside the results.

## Inspect the guest

Run these read-only checks inside the RHEL VM as the user who will run Podman.

```bash
cat /etc/redhat-release
uname -r
lscpu
free -h
df -h "$HOME"
getenforce
podman --version
podman info --format '{{.Host.Security.Rootless}}'
```

## Next steps

- Reproduce the deployment on a fresh VM with Ansible.
- Repeat the workload on a cloud instance and calculate cost per 1,000 generated tokens.
- Document which bottleneck appeared first and what changed after tuning.

<!-- EOF -->
