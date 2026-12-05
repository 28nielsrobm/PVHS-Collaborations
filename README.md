# PVHS-Collaborations

A temporary, browser-based group chat for approximately 4–6 users. It uses MQTT over secure WebSockets and needs no WebRTC bridge tab or account.

## Requirements

- Internet access
- A supported modern browser, such as Chrome on a Chromebook
- Access to:
  - `https://unpkg.com/` for the MQTT library
  - `wss://broker.hivemq.com:8884/mqtt` for the free public MQTT broker

## Open the Chat

You can use either:

- The GitHub Pages website for this repository, or
- A downloaded copy of `index.html` opened in a browser

## How to Use

1. Open `index.html` or the public website.
2. Enter a display name in **Your name**.
3. Enter or share the generated room code from **Room code**.
4. Everyone in the group enters the same room code and clicks **Join chat**.
5. Type in **Write a message** and press **Enter** or **Send**.
6. Click **Leave chat** or close the tab when finished.

A joining or leaving user is announced to the room. For a private or persistent chat, this implementation is not suitable.

## Technical Notes

- Chat works by publishing and subscribing to MQTT topics based on the room code.
- The public HiveMQ broker relays messages between browser clients.
- Messages are not stored by the page and are not saved for users who join later.
- The same `index.html` file can be used with no server or special Chromebook permissions.
- If one device cannot connect, make sure its network or school filter allows the MQTT library and WebSocket broker.

## Privacy and Limitations

This uses HiveMQ's free public, unauthenticated broker. Room codes and messages are not private. Anyone who knows a room code may connect and read or post messages.

Do not use this chat for personal, sensitive, confidential, or school-prohibited information. The public broker is intended for temporary testing and has no privacy or uptime guarantee.
