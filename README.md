#### Chromebook P2P Group Chat

A lightweight, serverless peer-to-peer (P2P) group chat app built into a single HTML file. It uses WebRTC data channels and URL-encoded handshakes so students and friends can chat directly across browsers without a backend signaling server or database. 

#### Features

* **Zero Backend Required:** Runs entirely in the browser using WebRTC RTCDataChannel.
* **URL-Based Handshake:** Encodes WebRTC session descriptions (SDP) directly into shareable #code=... URL hashes.
* **Star-Topology Group Chat:** One host can connect multiple peers; the host automatically relays incoming messages to everyone else in the room.
* **Cross-Network Support (STUN):** Uses Google's public STUN server (stun.l.google.com:19302) to establish connections across different networks and bypass .local mDNS restrictions.
* **Single-File Deployment:** No build tools, npm packages, or external assets required.

#### Requirements & Hosting

Because the app validates that share links use http:// or https://, **you must serve the HTML file over a web server** (opening it directly as a file:// path will trigger an "Invalid share link" error). 

#### Easy Ways to Host

* **GitHub Pages:** Upload index.html to a repository and enable GitHub Pages.
* **Local Development Server:** Run python3 -m http.server 8000 in the folder and visit http://localhost:8000.
* **Static Hosts:** Drop the file into Netlify, Vercel, or Cloudflare Pages.

#### How to Connect & Chat

Connections use a 3-step manual handshake between a **Host** and each **Guest**. 

#### 1. Host Creates an Invite

1. Open the hosted page and enter your display name.
2. Click **1. Host: New Invite Link** and wait ~2.5 seconds for the link to generate.
3. Click **Copy Share Link** and send the full URL to your friend (via email, Google Doc, chat, etc.).

#### 2. Guest Accepts & Sends a Reply

1. Open the invite link sent by the host (the code will auto-fill into the bottom box).
2. Enter your display name and click **3. Accept / Connect**.
3. Wait ~2.5 seconds for your **Reply link** to appear in the top box, then click **Copy Share Link** and send it back to the host.

#### 3. Host Completes the Connection

1. Paste the friend's reply link into the **2. Paste a friend's invite or reply link here...** box.
2. Click **3. Accept / Connect**.
3. Once connected, the counter at the top updates and you can start messaging.

**Adding more friends:** Repeat Steps 1–3 for each additional person. Only one pending invite can be active at a time—finish connecting one friend before generating a new invite link for the next. 

#### Troubleshooting & Limitations

* **Long Share Links:** WebRTC session descriptions contain network and encryption metadata, making the URLs long. If a messaging app truncates the URL, share it through a plain-text doc or URL shortener.
* **Strict Firewalls / Symmetric NAT:** While STUN handles most home and school networks, strict symmetric NATs or school networks with **AP/client isolation** enabled may block direct peer-to-peer UDP traffic (which requires a TURN relay server).
* **Host Must Stay Online:** Messages are routed through the host's browser tab. If the host closes or refreshes their tab, the group chat disconnects.

#### License

Free to use, modify, and share for any projects. I would prefer if it was small scale, as that is it's intended purpose. (Schools might discover it if it gets too popular and take it down).
