Below are some common issues that I can easily see *ocurring* and not necessarily commonly asked, since I do not expect this repo to gain any interest or traction. D:


**Q**: Why can only my PC connect to my server?

**A**: Sometimes the server config (`usr/config/server.json`) is set to bind the voip server to `127.0.0.1`, this is your host machine's loopback address, and will only accept connections from itself (i.e. your computer). To allow connections from all interfaces, set the `server_ip` to `0.0.0.0`.