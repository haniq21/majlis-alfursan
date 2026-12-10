Install Node.js LTS. Open terminal in this folder and run node server.js.
Open http://localhost:8080. Create room. Share the network IP URL with room query to participants on the same Wi-Fi (replace localhost with the Network address printed in terminal).
For public hosting deploy this folder as a Node web service, start command node server.js, no dependencies. Rooms are in memory and reset on server restart. Host authorization uses a random session token kept in the host browser; do not share that browser session. No public hosting is included.
