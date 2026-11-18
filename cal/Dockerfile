FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl wget git tmux cron \
      python3 python3-venv python3-pip \
      nodejs npm build-essential \
      ripgrep jq unzip zip less nano vim-tiny locales tzdata \
    && rm -rf /var/lib/apt/lists/* \
    && locale-gen en_GB.UTF-8

# Runtime libraries for headless Chromium (Playwright), so Cal can screenshot
# and check pages it builds. The browser itself is installed per-user in ~.
RUN apt-get update && apt-get install -y --no-install-recommends \
      libnss3 libnspr4 libatk1.0-0t64 libatk-bridge2.0-0t64 libcups2t64 \
      libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 \
      libgbm1 libpango-1.0-0 libcairo2 libasound2t64 libdbus-1-3 fonts-liberation \
    && rm -rf /var/lib/apt/lists/*

# build-essential is not optional. @tobilu/qmd depends on better-sqlite3, a
# native module. When npm finds no prebuilt binary matching the base image's
# node/ABI it falls back to `node-gyp rebuild`, which needs make and g++.
# Without them the build dies at `not found: make` — which is exactly what
# happened on 2026-08-24, because `ubuntu:26.04` is a rolling tag and the base
# had moved to node 22.22.1 / python 3.14 since the last successful build.
# The image had always been one base-image bump away from this.

# London clock everywhere — session, cron jobs, subprocesses — regardless of
# env inheritance (Cal's 2026-08-10 BST bug: bare `date` ran an hour behind).
ENV TZ=Europe/London
RUN ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime \
    && echo Europe/London > /etc/timezone

# uid 1000 must match padraig on the host so the bind mounts are writable.
# Ubuntu's base image ships a stock 'ubuntu' user at uid 1000 — replace it.
RUN userdel -r ubuntu 2>/dev/null || true \
    && useradd -m -u 1000 -s /bin/bash cal

# Tools installed system-wide (/usr/local), never into /home/cal — the home
# directory is a bind mount at runtime and would shadow anything put there.
# Claude Code is the exception: it is the native build in ~/.local/bin,
# installed and updated at boot by entrypoint.sh, so it survives rebuilds and
# can self-update. No npm copy — it went stale and shadowed the native one.
ENV PATH=/home/cal/.local/bin:${PATH}

# qmd runs on node 22, whose built-in fetch ignores HTTP(S)_PROXY unless this
# is set — and with no external DNS in the container an unproxied fetch hangs
# forever holding the sqlite index open. Set image-wide so the CLI and the
# `qmd mcp` server Claude spawns both get it (cron scrubs its environment, so
# pa/schedule.cron sets the same two variables itself). INDEX_PATH points every
# qmd invocation at the real index on the vault bind mount; the default
# (~/.cache/qmd/index.sqlite) is empty and makes searches look like misses.
ENV NODE_USE_ENV_PROXY=1
ENV INDEX_PATH=/home/cal/vault/.qmd/index.sqlite
RUN npm install -g @tobilu/qmd

# Agent UI (/home/cal/agent-ui) runs TypeScript directly, which Ubuntu's Node
# 22 is built without. A pinned official Node 24 sits beside it, off PATH, so
# nothing else changes runtime; .mcp.json names /opt/node24/bin/node.
RUN curl -fsSLo /tmp/node24.tar.xz https://nodejs.org/dist/v24.22.2/node-v24.22.2-linux-x64.tar.xz \
    && echo "48cc0e21e048790e54c0cf5749c2725005313d652651c40b7a21feb9697aaf75  /tmp/node24.tar.xz" | sha256sum -c - \
    && mkdir -p /opt/node24 && tar -xJf /tmp/node24.tar.xz -C /opt/node24 --strip-components=1 \
    && rm /tmp/node24.tar.xz
RUN curl -fsSL https://bun.sh/install | BUN_INSTALL=/usr/local bash
RUN curl -LsSf https://astral.sh/uv/install.sh | env UV_INSTALL_DIR=/usr/local/bin sh

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod 755 /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
