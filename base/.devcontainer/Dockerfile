# The image every dcc project starts FROM (localhost/dcc-base), built once
# per host with `dcc base`: the layers below are stored one time, not one
# time per project. Holds what all projects share — the firewall's tools,
# Codex, and node, gh and Claude Code from the devcontainer features in
# devcontainer.json next to this file. No policy in here: allowlist, harness
# and managed settings go in with each project's own Dockerfile.
FROM mcr.microsoft.com/devcontainers/base:ubuntu24.04

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ipset iptables dnsutils jq curl ca-certificates python3 bubblewrap \
    && rm -rf /var/lib/apt/lists/*

ARG CODEX_VERSION=latest
RUN curl -fsSL https://chatgpt.com/codex/install.sh \
        | env CODEX_RELEASE="$CODEX_VERSION" CODEX_NON_INTERACTIVE=1 \
              CODEX_INSTALL_DIR=/usr/local/bin CODEX_HOME=/usr/local/lib/codex sh
