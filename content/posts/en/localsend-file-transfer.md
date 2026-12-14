---
{
  "title": "LocalSend File Transfer Between Your Phone and Computer",
  "slug": "localsend-file-transfer",
  "description": "Send files and text over your local network with free LocalSend. Includes browser downloads, device discovery fixes, and a tested CLI workflow.",
  "publishedAt": "2026-12-14T01:48:00.000Z",
  "categories": ["Developer Tools"],
  "cover": "/article/localsend-file-transfer/images/cover.webp"
}
---

[LocalSend](https://localsend.org/) transfers files and text directly between nearby devices on a local network that allows them to communicate. Install the app on your phone and computer, choose the other device, and send. No account or cloud upload is required.

It is a useful route for moving an original video from your phone or a PDF from your computer to the device beside it. Clients are available for Windows, macOS, Linux, Android, and iOS.

LocalSend is free software under the [Apache 2.0 license](https://github.com/localsend/localsend/blob/v1.19.1/LICENSE). There is no transfer subscription. Downloading the software requires internet access; local transfers can work without an internet connection once it is installed.

## Install both clients and send a small file

Start at the [official download page](https://localsend.org/download) and select each device's platform. It links to app stores and official packages; [GitHub Releases](https://github.com/localsend/localsend/releases) also provides installers and archives.

On a Mac using Homebrew:

```bash
brew install --cask localsend
```

1. Open LocalSend on both devices and connect them to a local network that permits communication between them. An Ethernet-connected computer and a Wi-Fi phone can work together.
2. Check the receiver's displayed device name. Find that name in the sender's nearby device list.
3. Select a file on the Send tab and choose the receiver. Check the sender and filename on the receiving device, then accept.
4. When the transfer finishes, open the saved file. Check the receiver's settings for its destination and save options.

Try an unimportant image before sending a long video. Keep the phone's app in the foreground during the transfer, then open the result.

The text option also sends a URL or short command without routing it through a messaging app. Normal client transfers use HTTPS by default. Keep incoming-request confirmation enabled, or configure a PIN where appropriate.

## A browser can receive a temporary share

For an occasional recipient, select files in the sending client and choose **Share via link**. The app provides a local address for the recipient's browser:

```text
http://192.168.1.20:53317
```

Use the sender's actual displayed address. The recipient still needs a network path to that device. Open the page, complete any approval requested on the sender, and click a filename to download. Keep the share open until the download finishes, then stop sharing.

I served a file with the official 1.19.1 CLI and downloaded it in a browser on the same Mac. The 16 MiB file matched its original SHA-256 hash. This is the actual download page:

![LocalSend's local browser share listing the sample.bin test file for download](/article/localsend-file-transfer/images/browser-share.webp)

**Link sharing defaults to unencrypted HTTP.** The [official protocol](https://github.com/localsend/protocol#5-reverse-file-transfer-http-aka-download-api) explains that browsers do not automatically trust a client's self-signed certificate. For private files, I prefer installing both clients and retaining default HTTPS. Use a temporary HTTP share on a trusted local network and close it afterward.

The separate `web.localsend.org` application currently tells visitors to open that site in another browser and says native-app support will come in a future version. To download files selected in a native client, use that client's **Share via link** feature, which serves its own local page.

## When the other device does not appear

Start with default settings and check the network path in order.

**Check the network first.** Try connecting both devices to the main network of one home router. Guest Wi-Fi often enables AP isolation, allowing internet access while blocking communication between clients. Two devices loading websites successfully does not prove they can reach each other.

**Check local network permissions.** On iPhone, iPad, or Mac, allow LocalSend access to the local network in the system's privacy settings. On your trusted Windows home network, use the appropriate private-network profile and allow the app through its firewall rules. Keep public Wi-Fi protections in place.

**Check both protocols.** The [official README](https://github.com/localsend/localsend/tree/v1.19.1#setup) specifies inbound **TCP and UDP port 53317** by default. Discovery uses UDP, including the default multicast address `224.0.0.167`; file transfer uses TCP. Allowing only one can leave discovery or connection failing. Local communication does not require forwarding this port from the public internet.

**Check VPN and custom settings.** Some VPNs block LAN traffic. Inspect their local-network access option. If you changed LocalSend's port, multicast address, or encryption setting, compare the configuration on both devices.

Finally, try manual sending with the receiver's local IP address. If that works, investigate multicast and automatic discovery. If it also fails, keep checking isolation, firewall rules, and VPN routing. Entering an IP cannot make an isolated network reachable.

## Send from the terminal and check the received files

The official project also provides `localsend-cli`. Its [installation instructions](https://github.com/localsend/localsend/tree/v1.19.1#command-line-interface) support Homebrew on macOS and Linux:

```bash
brew install localsend-cli
localsend-cli --version
```

With LocalSend open on the receiving device, select a discovered destination interactively:

```bash
localsend-cli send report.pdf
```

Or supply its exact, unique alias. Replace `Cute Tomato` with the receiver's displayed name:

```bash
localsend-cli send --to "Cute Tomato" report.pdf
localsend-cli send --to "Cute Tomato" --text "https://localsend.org"
```

The receiver accepts the incoming file request. To use the CLI itself as a receiver with a dedicated destination:

```bash
mkdir -p localsend-inbox
localsend-cli --alias "My Laptop" --destination ./localsend-inbox
```

Press `Y` to accept an incoming request, `N` to reject, and `Ctrl+C` to quit when idle. The GUI and CLI compete for the default port if both run on one computer; close the instance you are not using.

I tested **two separate official 1.19.1 CLI instances on an Apple Silicon Mac**, assigning different ports. The text message arrived successfully, and all three received files matched their originals' SHA-256 hashes:

| Sent sample | Received result |
| --- | --- |
| `sample.bin`, 16 MiB | Complete file |
| `资料/说明.txt`, 85 bytes | `说明.txt` |
| `empty.txt`, 0 bytes | Empty file received |

One detail matters for folders: **the 1.19.1 CLI receiver saved these files in a flat directory.** It did not preserve the nested source path. Zip a folder before sending when its directory structure needs to survive, then inspect it after extraction.

This was a same-Mac transfer check, not a phone-to-computer speed benchmark. Real transfer speed depends on Wi-Fi signal, router, network interfaces, and storage. Establish connectivity with a small file before trying your own large files.

For an important transfer, calculate a hash on the original and received copies. On macOS:

```bash
shasum -a 256 "sample.bin"
```

Matching results confirm matching file contents.

For sharing beyond the local network, the earlier [FFmpeg compression guide](/en/blog/ffmpeg-video-compress) can help prepare a smaller video. The [local PDF workflow](/en/blog/free-local-pdf-tools) handles merging and compressing documents before transfer. Use [restic backups](/en/blog/restic-backup-restore) when those files also need recoverable history.

Start with one image: select the other device, accept it, and open the saved result. That gives the next original video or document a direct route to the computer beside you.
