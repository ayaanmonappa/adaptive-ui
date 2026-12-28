# Can a phone or iPad browser act as a live drawing pad for a laptop?

Research for [issue #5](https://github.com/ayaanmonappa/adaptive-ui/issues/5). Sources and prices checked 2026-12-28. Nothing here was tested on a device; claims marked **Inference** or **Unverified** are not backed by a source.

## Short answer

**Yes, and without accounts, a database, or notes stored on a server.** It does need one small server part, because two browsers cannot find each other unaided.

- **Minimum server part:** one WebSocket relay that joins two browsers in a temporary room and forwards messages. It stores nothing, and can be made unable to read the drawing.
- **Pairing:** the laptop shows a QR code; the iPad or phone scans it and opens a drawing page.
- **Ownership:** the laptop keeps the only saved copy of the note. This is a live link, not sync. It does not let a Student open their notes on a second device.
- **Cost:** $0 to about $6 a month at pilot size on Cloudflare.
- **Prefer a relay to peer-to-peer.** WebRTC still needs a server to connect, and some campus networks block the direct path that is its main benefit.
- **Main risk: palm rejection, not networking.** In released Safari, a hand touching the iPad before the Apple Pencil can stop the page receiving any Pencil input. WebKit fixed this in November 2026, but the source branch matching Safari 27.3 does not contain the fix. Test this on a real iPad before committing to the feature.

## Pairing without accounts

1. The laptop generates a random room ID and encryption key.
2. It shows a QR code for a link such as `https://<app>/pad#<room>.<key>`.
3. The Student scans it. The iPad Camera app [shows a link to tap](https://support.apple.com/guide/ipad/scan-a-qr-code-ipad1be06c51/ipados), so nothing needs installing.
4. Both browsers connect to the relay using the room ID, and the laptop sends the current diagram.

Text after `#` in a link [is not sent to the server](https://plus.excalidraw.com/blog/end-to-end-encryption); Excalidraw uses this to share encrypted drawings. Anyone who can see the QR code can join, so the room should accept two devices only, expire, and show the Student when a device connects (design recommendation).

## Relay or peer-to-peer

| | WebSocket relay | WebRTC peer-to-peer |
|---|---|---|
| Server parts | One relay | Signalling server, STUN, and TURN for blocked networks |
| Path of the ink | Always through the relay | Direct if allowed, otherwise through TURN |
| When devices cannot reach each other | Unaffected | Fails without TURN |
| Encryption | We add it in the browser | Built in |
| Fit for v1 | **Recommended** | Only if measured relay delay is too high |

**WebRTC is not serverless.** Two devices must [exchange connection details through a server both can reach](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling), over any transport. Hosted signalling such as [PeerServer](https://github.com/peers/peerjs-server) brokers the connection without proxying the data. TURN also needs [short-lived credentials issued by a back end](https://developers.cloudflare.com/realtime/turn/generate-credentials/). **Inference:** the signalling server is roughly the same work as the relay, so WebRTC adds parts and removes none.

Passing connection details by QR code in both directions could remove signalling, but the laptop would have to scan the iPad's screen, and blocked networks would still fail. Not recommended.

## Campus network limits

- **Device-to-device traffic may be blocked.** Dartmouth [restricts wireless-to-wireless communication](https://services.dartmouth.edu/TDClient/1806/Portal/KB/ArticleDet?ID=109253), including on eduroam. Cisco controllers offer this [as a per-network setting, off by default](https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-13/config-guide/b_wl_17_13_cg/peer-to-peer-client-support.pdf), so it varies by campus.
- **Local discovery may also fail.** Browsers can hide a device's local address behind an mDNS name. If that name does not resolve, [the address is ignored](https://datatracker.ietf.org/doc/html/draft-ietf-mmusic-mdns-ice-candidates) and WebRTC falls back to other routes (expired draft). Dartmouth's page says its network does not support mDNS; [CU Boulder does not enable multicast](https://oit.colorado.edu/services/network-internet-services/wi-fi/known-issues).
- **A relay avoids both.** Each device makes an ordinary outbound secure connection. The devices can even be on different networks, such as a phone on mobile data. **Inference:** this should work wherever the web app itself loads, but a network could still block WebSockets.
- **If WebRTC is used,** choose a TURN service offering [TLS on port 443](https://developers.cloudflare.com/realtime/turn/), the port normal web traffic uses.

No source gave the share of campuses that block device-to-device traffic. **Unverified.**

## Stylus pressure and palm rejection

### Supported

| Feature | Safari since | Use |
|---|---|---|
| [Pointer Events, including Apple Pencil](https://developer.apple.com/documentation/safari-release-notes/safari-13-release-notes) | 13 | Tell pen from finger |
| [Pressure and tilt](https://github.com/mdn/browser-compat-data/blob/main/api/PointerEvent.json) | 13 | Line width |
| [Coalesced events, predicted events, pen angle](https://developer.apple.com/documentation/safari-release-notes/safari-18_2-release-notes) | 18.2 | Smoother lines, less visible lag |

Chrome also supports pressure, tilt and coalesced events, per the same MDN compatibility data. Hardware without pressure must [report a constant 0.5](https://www.w3.org/TR/pointerevents3/), so finger drawing should use a fixed line width.

### The palm problem

[WebKit bug 269535](https://bugs.webkit.org/show_bug.cgi?id=269535) is titled "No pointer events from Apple Pencil while touch present". Canva reported that if a hand rests on the screen before drawing starts, the page gets no Pencil events. It reproduced this on iPadOS 18 and 26, and still saw it in the iOS 27 developer beta in June 2026. Another developer calls it easy to trigger by accident.

- **Fix:** [landed in WebKit on 2026-11-11](https://github.com/WebKit/WebKit/pull/80512).
- **Not in the current release, as far as the public source shows:** Safari 27.3 [shipped 2026-12-14](https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes). The change and its test are absent from [the matching branch](https://github.com/WebKit/WebKit/blob/safari-7626.1.17-branch/Source/WebKit/UIProcess/ios/WKTouchEventsGestureRecognizer.mm).
- **Unverified:** which iPadOS release will include it, and how often it happens in normal handwriting.
- **No reliable web workaround found.** One project [tried cancelling touches and rejected the change](https://github.com/Joost-8/FineNotes/pull/569).

The specification says devices [may ignore touch while a pen is in use](https://www.w3.org/TR/pointerevents3/). That helps only once the pen is already down.

Sensible design either way: once a pen is seen, ignore finger input for drawing; set `touch-action: none` on the canvas, which [applies to all pointer types](https://www.w3.org/TR/pointerevents3/); and offer a finger mode for phones. Developers also report iPadOS gestures such as Scribble interrupting strokes; I saw this only in search excerpts, so it is **unverified**.

## Latency

- **Ink under the pen is drawn on the iPad itself,** so network delay does not affect how drawing feels. Only the laptop copy lags.
- **Laptop delay** is roughly the batching interval plus the trip from iPad to relay to laptop. **Unverified:** I have no measured figure.
- **Batch points,** for example 30 messages a second. Cloudflare [recommends batching](https://developers.cloudflare.com/durable-objects/best-practices/websockets/) over many small messages.
- **Relay location:** a Durable Object is [created near the first request and does not move](https://developers.cloudflare.com/durable-objects/reference/data-location/). A new room per pairing keeps it close to the Student.

## Hosting cost

### Recommended: Cloudflare Workers with one Durable Object per room

A Durable Object is a small server instance that [can coordinate several WebSocket clients](https://developers.cloudflare.com/durable-objects/best-practices/websockets/), so both devices reach the same place.

| | Free | Paid ([$5/month minimum](https://developers.cloudflare.com/workers/platform/pricing/)) |
|---|---|---|
| [Requests](https://developers.cloudflare.com/durable-objects/platform/pricing/) | 100,000 a day | 1 million a month, then $0.15 per million |
| [Duration](https://developers.cloudflare.com/durable-objects/platform/pricing/) | 13,000 GB-s a day | 400,000 GB-s a month, then $12.50 per million |

Twenty incoming messages count as one request, outgoing messages are free, and there is no bandwidth charge.

**My estimate,** assuming 30 messages a second of non-stop drawing:

- One hour uses 5,400 requests and 461 GB-s.
- The free plan covers about 18 drawing hours a day across all Students. Beyond a limit, operations may fail until 00:00 UTC.
- Thirty Students drawing five hours a week each is about 650 hours a month: **about $5.45 on the paid plan**.

### Alternatives

- **Vercel only:** Vercel Functions [now support WebSockets](https://vercel.com/docs/functions/websockets), but two clients in a room can land on different instances, so it needs Redis as well. Connections close at the function time limit, [five minutes on Hobby](https://vercel.com/docs/plans/hobby). Hobby is also limited to [personal or non-commercial use](https://vercel.com/legal/terms). The Next.js app can stay on Vercel while the relay runs on Cloudflare.
- **WebRTC with Cloudflare TURN:** the [first 1,000 GB a month is free, then $0.05 per GB](https://developers.cloudflare.com/realtime/sfu/pricing/). Drawing data would not approach that. The cost is complexity, not money.

## Privacy

**The drawing can be live without a server storing or reading it.**

- Encrypt each message in the browser with the key from the QR code. The relay then sees only encrypted data, plus IP addresses, timing and message sizes.
- Use a fresh nonce for every message. Excalidraw's article uses a fixed one, which [is safe only because each key encrypts once](https://plus.excalidraw.com/blog/end-to-end-encryption).
- The relay should not write to storage or log messages.
- Tell Students that ink passes through a relay. The "stays in your browser" promise needs that exception.
- **Limit:** Students still trust the app, since we serve the code that handles the key.

WebRTC data channels are [always encrypted](https://www.rfc-editor.org/rfc/rfc8827.txt), but the same standard notes the signalling server could still intercept unless keys are checked separately. WebRTC may also reveal each device's IP address to the other, which matters little when one Student owns both.

## Smallest version that works

1. A "Draw on another device" button on a diagram, which shows a QR code.
2. A drawing page with pen, eraser, undo and a finger mode.
3. One relay: two devices per room, encrypted messages, no storage.
4. The laptop saves strokes into the note. The iPad keeps strokes only until the laptop confirms them, then resends any unconfirmed ones after a reconnect.
5. On reconnect, the laptop sends the whole diagram again.

**Reconnecting is required, not polish.** Safari can close a WebSocket [because of suspension](https://bugs.webkit.org/show_bug.cgi?id=228329). A [screen wake lock](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API) can keep the iPad awake, but is released when the page is hidden.

**Dependencies:** diagrams must be stored as strokes or shapes rather than images, and the laptop tab must stay open.

**Leave out:** accounts, a database, note browsing on the iPad, offline merging, several pads at once, and WebRTC.

### Options with no server at all

- **Draw in the app on the tablet itself.** Notes made there stay there, so this does not meet the request.
- **Apple's [Insert from iPhone or iPad > Add Sketch](https://support.apple.com/en-us/102269).** Needs a Mac, the same Apple Account, and an app that supports it. **Unverified:** whether it works in a web page. It would not give editable strokes.

## What this means for the sync decision

- **This does not justify accounts or cloud sync.** It needs a temporary relay only.
- **It does not solve backup** or reading notes on another device.
- **It adds a second deployed service** that one person must keep running.
- **Suggested order:** make drawing on the laptop work first, run the iPad palm test, then decide whether the live pad belongs in v1.

## Open questions

1. How often does the palm problem occur on a pilot Student's iPad, and which iPadOS release fixes it?
2. What delay do Students see on the laptop over real campus Wi-Fi?
3. How many pilot Students own a tablet with a pressure-sensitive stylus? A phone and finger may not beat a laptop trackpad.
4. Which diagram format will be chosen, and can it accept strokes one batch at a time?
5. Should a paired device stay paired for one diagram, one note, or one sitting?
