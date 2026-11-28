# GRADIT Chat

GRADIT gives students a named room for a live text conversation. Two people who join the same room can exchange messages and see join and disconnect notices. Messages live in the browser session and room membership lives in the Node process. A newcomer sees new messages after joining.

This repository pins two Git submodules: the [React client](https://github.com/RetiredEp/GRADIT-React-App) in `client/` and the [Socket.IO server](https://github.com/RetiredEp/GRADIT-Node.js-App) in `server/`.

## Run both halves

Install Git, Node.js and npm. Clone with submodules so the component directories contain their source:

```sh
git clone --recurse-submodules https://github.com/RetiredEp/GRADIT-Chat-Application.git
cd GRADIT-Chat-Application
```

For an existing clone, run `git submodule update --init --recursive`. The pinned client already connects to `http://localhost:5000`. If you use the standalone client default branch instead, change its hosted URL in `src/components/Chat/Chat.js` to this local address.

In separate terminals, starting at the repository root:

```sh
cd server
npm install
npm start
```

```sh
cd client
npm install --legacy-peer-deps
npm start
```

Open `http://localhost:3000` in two tabs. Choose different names and the same room, then send a message from either tab. Use a third tab in a different room to check message isolation.

## Message flow

The client emits `join` with a name and room. The server normalizes both, rejects duplicate names within a room and associates each accepted member with a socket ID. A `sendMessage` event broadcasts a `message` to that room. Disconnecting removes the member from the server's in-memory list.

Names are self-selected and rooms are open to anyone who knows the name. This prototype has no account system, private-room invitation mechanism or persistent transcript.
