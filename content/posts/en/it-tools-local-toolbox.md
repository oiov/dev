---
{
  "title": "Self-host IT-Tools: a local toolbox with offline checks",
  "slug": "it-tools-local-toolbox",
  "description": "Build a free local IT-Tools instance for JSON to YAML, URL encoding, and timestamps. Includes offline reload tests and the route fallback for static hosting.",
  "publishedAt": "2026-12-20T08:09:20.000Z",
  "categories": ["工具分享", "建站"],
  "cover": "/article/it-tools-local-toolbox/images/cover.webp"
}
---

IT-Tools puts JSON to YAML, URL encoding, timestamp conversion, and other small utilities in one free application you can run on your computer. Downloading dependencies and building it require a connection. The conversions below run in the browser and also worked after offline reloads once their assets were cached.

When editing configuration or checking logs, finding a converter can take longer than using it. I prefer keeping a few useful tools behind one bookmarked address.

## Try the website, then build a local copy

The official website is [it-tools.tech](https://it-tools.tech/). The source is [CorentinTh/it-tools](https://github.com/CorentinTh/it-tools), under the [GPLv3 license](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/LICENSE). Running your own copy requires no account, card, or promotional offer. An existing computer is sufficient; a rented server and domain have their own costs.

The README offers Docker deployment, but the application builds to static files. The official Dockerfile builds `dist` and serves it with Nginx. You can build the same files locally without Docker.

I used macOS, Node.js `24.15.0`, and pnpm `9.11.0`. These commands use a macOS/Linux shell; Windows users can use WSL.

```bash
git clone https://github.com/CorentinTh/it-tools.git
cd it-tools
git checkout d505845f918e946ec300af7b36efc107e2f66e9e

npx --yes pnpm@9.11.0 install --frozen-lockfile
VITE_TRACKER_ENABLED=false VITE_VERCEL_ENV=production \
  npx --yes pnpm@9.11.0 build

./node_modules/.bin/vite preview \
  --host 127.0.0.1 --port 5050 --strictPort
```

Open `http://127.0.0.1:5050` and leave the terminal running. `Ctrl+C` stops the local server. To start it again, enter the project directory and run the last two lines, which use the locally installed Vite binary.

The commands pin the tested source commit and the package manager version declared by the project. `VITE_TRACKER_ENABLED=false` disables its optional Plausible analytics during the build. `VITE_VERCEL_ENV=production` selects the production configuration; it does not require a Vercel account.

The loopback address serves only this computer. Opening `127.0.0.1` on a phone refers to the phone itself. To use the tools from other devices, serve the build on your LAN or a static website host.

## Convert JSON to YAML and check the types

Open **JSON to YAML converter**, at `/json-to-yaml-converter`, and paste this sample configuration:

```json
{
  "name": "我的工具箱",
  "port": 8080,
  "enabled": true,
  "tags": ["dev", "local"],
  "code": "0012"
}
```

The result appears immediately:

```yaml
name: 我的工具箱
port: 8080
enabled: true
tags:
  - dev
  - local
code: "0012"
```

![The local IT-Tools JSON to YAML converter preserves Chinese text, a number, a boolean, an array, and a string with leading zeroes](/article/it-tools-local-toolbox/images/json-yaml.webp)

The port remains a number, `enabled` remains a boolean, and `code` keeps its quotes. Pasting this YAML into **YAML to JSON converter** restored an object identical to the input, including the leading zeroes in `0012`.

Changing `true` to `tru` produced `Provided JSON is not valid.` and cleared the output. Check that message before copying a result back into a project.

The converter [parses input with JSON5](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/src/tools/json-to-yaml-converter/json-to-yaml.vue), which accepts some syntax beyond standard JSON. Use your project's strict JSON validator when the final deliverable is a `.json` file.

## Encode a URL parameter without confusing spaces and plus signs

Open **Encode/decode URL-formatted strings**, at `/url-encoder`, and enter:

```text
开发 工具+?
```

The encoded result is:

```text
%E5%BC%80%E5%8F%91%20%E5%B7%A5%E5%85%B7%2B%3F
```

Decoding it restores the Chinese text, space, plus sign, and question mark.

The tool [uses `encodeURIComponent` and `decodeURIComponent`](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/src/tools/url-encoder/url-encoder.vue). It is useful for individual parameter values. Encoding a complete URL also escapes its colons and slashes.

There is a useful distinction when debugging requests: `hello+world%20test` decodes to `hello+world test`. The plus sign stays a plus sign. Form-encoded query strings commonly use `+` for a space, and this tool does not perform that extra form parsing. Establish whether you are inspecting a parameter value or a whole form query string first.

## Match timestamp units before checking the time

**Date-time converter**, at `/date-converter`, attempts to recognize the input format. You can also choose it from the dropdown.

| Input | Format |
| --- | --- |
| `1704067200` | Unix timestamp, seconds |
| `1704067200000` | Timestamp, milliseconds |

Both inputs produced the same **UTC format** value:

```text
Mon, 01 Jan 2024 00:00:00 GMT
```

With the browser in the Asia/Shanghai time zone, the ISO 8601 field displayed `2024-01-01T08:00:00+08:00`. Local date output follows the browser's time zone. Start with the UTC field when comparing server logs.

If timestamps are all you need, the earlier [Cloudflare Workers timestamp tool](/en/blog/cloudflare-workers-free-tool) uses two files and is easy to customize. IT-Tools suits a collection of different converters.

## Check offline reloads for the tools you need

After the production build's Service Worker was ready, I put the test page into offline mode and reloaded the JSON to YAML, URL encoding, and date conversion pages. Each still accepted input and returned results. The JSON/YAML round trip also passed. These operations require no conversion API.

Offline caching has a defined scope. The default build reported that two large modules, `mac-address-lookup` and `text-diff`, were excluded from precaching. Open and reload the particular tools you need while offline before relying on them.

If only your internet connection is down, a running local server can still serve files from `dist`. If the local server is stopped too, reopening the application depends on browser caches. A new browser, a new origin, or cleared site data needs the assets loaded again.

I would keep the build directory and a way to start its local server. Visiting the home page once is insufficient evidence that every module is available offline.

## Static hosting needs a route fallback

For use on this computer, the local preview is sufficient. For a NAS or an existing server, deploy the contents of `dist`. Visitors need a browser; the server does not need to keep a Node.js build process running.

IT-Tools uses browser routing for paths such as `/url-encoder`. Requests to those paths must fall back to `index.html` so the application can select the tool. The [included Nginx configuration](https://github.com/CorentinTh/it-tools/blob/d505845f918e946ec300af7b36efc107e2f66e9e/nginx.conf) uses:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

If the home page works and clicking into a tool works, but refreshing that tool returns 404, check this fallback. This configuration serves the application at the domain root. A subdirectory such as `/tools/` also needs an appropriate build base and server path configuration.

Keep serving the files over HTTP: double-clicking `dist/index.html` does not replace the server because the build loads scripts using website paths. To update, install dependencies from the corresponding lockfile, rebuild, and replace the static files. If the old interface persists, check the Service Worker's update state.

Bookmark the three tools you actually use. The next configuration edit, URL parameter check, or log investigation can start from the same address.
