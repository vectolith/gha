# gha

Self-hosted GitHub Actions runners on **Ubuntu 26.04 LTS (Resolute Raccoon)**,
in the same spirit as ggml-org/gha: one small script or container that turns a
box you own into a runner with a predictable label set.

Default labels: `self-hosted, linux, x64, ubuntu-26.04`
Runner version pinned in `install-runner.sh` and `Dockerfile` (2.338.2).

## Which way

**Native install** - full machine, systemd service, survives reboots,
suitable for a persistent build box:

```bash
gh auth login   # or mint a token yourself
TOKEN=$(gh api -X POST repos/OWNER/REPO/actions/runners/registration-token --jq .token)
sudo REPO_URL=https://github.com/OWNER/REPO RUNNER_TOKEN=$TOKEN ./install-runner.sh
```

Registration tokens expire after 1 hour, so mint them immediately before use.

**Container** - ephemeral, one job per container, good for a fleet:

```bash
docker build -t vectolith/gha-ubuntu26:latest .
REPO_URL=https://github.com/OWNER/REPO RUNNER_TOKEN=$TOKEN docker compose up -d --scale runner=2
```

Ephemeral runners re-register for every job, so the token has to be fresh;
for long-lived fleets use a GitHub App token instead of a PAT.

## Requirements

- Ubuntu 26.04 LTS, x86_64 (arm64 works by changing `RUNNER_ARCH`/URL suffix to `arm64`)
- 2 vCPU / 4 GB feels like the floor; 8 GB if you build C++ projects
- Outbound HTTPS to github.com and the artifact/CDN hosts

## Notes

- `ubuntu-latest` moved to Ubuntu 26.04 on GitHub-hosted runners in November 2026,
  so a self-hosted 26.04 box matches hosted behaviour and avoids surprise glibc bumps.
- The runner service runs as an unprivileged user with passwordless sudo only
  because CI needs it; drop the sudoers file if your jobs don't.
- Never register a runner on a public repo you don't trust: workflows can run
  arbitrary code on the host.
