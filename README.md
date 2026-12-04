# cluster-phone

The phone page for [Custom Clusters](https://github.com/abbas03aa-dev/mgu-custom-clusters) on a BMW with iDrive 7: scan the QR code the car shows (the app's Phone tab, or the Showcase / Photo Dash theme's empty window) and send a picture or a short video clip to the Showcase theme (cluster), the Showcase HUD layout or the Showcase centre-screen design, or a photo to Photo Dash, and remove them again.

Served by GitHub Pages at <https://abbas03aa-dev.github.io/cluster-phone/>. One static file, `index.html`, with no server of its own:

- The QR code carries the car's channel name and a 256-bit key in the address's `#` part, which the browser never sends anywhere. The page keeps it in the phone's local storage so it works again without scanning.
- The phone does the work: it crops and scales a picture to raw pixels, and turns up to 10 s of a video into 12 frames a second of the cluster's 4:2:0 picture format.
- Each upload is deflated, cut into parts of at most 12 MB, each sealed with AES-256-GCM, and posted to the public relay [ntfy.sh](https://ntfy.sh) on the car's channel. The car follows the channel through the internet the MGU Store gives it, opens the parts with the same key, and answers "got" and "done" on the channel, also encrypted.

The relay sees the channel's name and encrypted bytes, nothing else. The car's side is `shared/relay.js` in Custom Clusters; keep the two in step.
