# Stopgap Agent Setup

> Last updated: December 2026

<img src="./example.png" width=540 />

Not a robust solution; a series of commands that gets an agent running locally
that's functional. Instructions not guaranteed to work exactly as written.

```sh
# -- System Dependencies --

cd .stopgap
brew bundle
npm install -g pm2 @pooled/cli
pipx install open-terminal

# -- Web Search --

mkdir -p `~/.search`
cp config/SearXNG/settings.yml ~/.search/settings.yml

# service
podman machine start
podman rm searxng
podman run -d --name searxng --restart always -p 8081:8080 -v "${HOME}/.search:/etc/searxng" searxng/searxng

# daemon
cp ./config/SearXNG/com.user.searxng-container.plist ~/Library/LaunchAgents/com.user.searxng-container.plist

# -- Inference + Terminal Access --

TERMINAL_PASSWORD=$(openssl rand -base64 32)

pm2 start "open-terminal run --host 127.0.0.1 --port 8082 --api-key ${TERMINAL_PASSWORD}" --name open-terminal
pm2 start "pooled host --allow-all --here --code R5T3 --ctx 128000 Qwen3.6" --name pooled-host
pm2 start "pooled serve R5T3" --name pooled-server
```

Finally open Open WebUI and import both the
[config.json](./config/OpenWebUI.json) - with `${TERMINAL_PASSWORD}` replaced -
and the [SYSTEM_PROMPT.md](./config/SYSTEM_PROMPT.md).

You can use `pm2 logs` to monitor all process logs.

## Issues _(to be addressed in full implementation)_

- Policy is checked at the start of each chat, not strictly enforced, and not
  per-turn. No audit log.
- Local machine access is not meaningfully locked down.
- Long-form prompting is not supported. Write out your longer prompts in a
  separate document before sending them. Export as markdown.
