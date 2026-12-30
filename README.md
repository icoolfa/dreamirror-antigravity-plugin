# Dreamirror for Antigravity

Generate AI images and videos with Dreamirror, poll or cancel tasks, list available models, and check your account balance from Antigravity.

## Setup

1. Clone the public repository and install the plugin directory:

   ```powershell
   git clone https://github.com/icoolfa/dreamirror-antigravity-plugin.git
   cd dreamirror-antigravity-plugin
   agy plugin install .
   ```

   You can also install it from Antigravity's `Plugins > Installed` UI.

2. Enable the plugin and provide a **Dreamirror Site API Key** when prompted.
   - Create a site API key at `https://dreamirror.tv/#/api-key` (sign in required).
   - Site keys can call all enabled image and video models; no per-model authorization is needed.

3. Start a new conversation and ask Antigravity to generate media with Dreamirror.

The plugin uses the remote Streamable HTTP MCP endpoint `https://dreamirror.tv/api/mcp` and sends your key only as the `Authorization: Bearer ...` header. The key is stored by Antigravity's plugin credential store, not in this package.

## Tools

- `dreamirror_list_models` — list available models for the current key.
- `dreamirror_generate_image` — start an image generation task.
- `dreamirror_generate_video` — start a video generation task.
- `dreamirror_get_task` — poll task status and get the result URL.
- `dreamirror_cancel_task` — cancel a running task.
- `dreamirror_get_balance` — query the Dreamirror account balance.

Tool calls consume Dreamirror credits. Tasks are asynchronous; poll `dreamirror_get_task` until the status is `completed` or `failed`. Local video/audio inputs currently need public URLs; local image inputs can use an HTTPS URL or a data URL where the client supports it.

## Limits

This plugin exposes Dreamirror's media-generation tools only. It does not expose the website AI advisor, canvas/project editing, local command execution, or local browser control.
