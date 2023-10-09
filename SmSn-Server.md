SmSn follows a client-server pattern in which there are multiple potential clients, and a single server application called SmSn Server.
This page assumes that you have already started SmSn server, and contains details on communicating with it.

SmSn Server normally piggybacks on Gremlin Server, and re-uses the latter's default WebSocket port of 8182; connect to `ws://localhost:8182/gremlin`.

