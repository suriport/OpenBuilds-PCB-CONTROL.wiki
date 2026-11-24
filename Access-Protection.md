# Access Protection

*[Deutsche Version](Zugriffsschutz)*

PCB-Control starts a small web server (port 3020, otherwise 3000/3200/3220) that the user interface
uses to talk to the main program. It is also reachable on the network for the mobile jog page.

In GrooveControl/OpenBuilds CONTROL this server accepted requests from **any** web page
(`Access-Control-Allow-Origin: *`). Any page open in a browser could have opened a connection to the
app and, for example, sent G-code to the machine via `/runjob`.

## What PCB-Control does differently

- On every start the program creates a random **session token** and passes it to the app window.
  The UI sends it with the Socket.IO connection and with `/runjob` and `/saveFile`.
- A request is only accepted if the host is local (`localhost`, an IP address, a plain host name,
  `*.local`) **and** it either carries the valid token, comes from the same origin (mobile jog page in
  a browser) or has no origin (`Origin`) at all.
- Requests to foreign host names are rejected completely, untrusted write requests with `403`.
- The wildcard headers `Access-Control-Allow-*` have been removed.

G-code, realtime commands, the queue and timing are not changed by this.

## What you notice

Usually nothing. The app and the mobile jog page in the phone's browser work as before. Own scripts
or web pages that accessed the API from outside are now rejected.
