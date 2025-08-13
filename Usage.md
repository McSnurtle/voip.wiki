Once the program is installed and setup (see [Installation](<>)), simply run the scripts as follows, running batch scripts (`.bat`) on Windows and shell scripts (`.sh`) for Unix:

## Examples :eyes:
**For a LAN pc-to-pc call**:
- Both machines should have their server's `server_ip` set to `0.0.0.0`.
- Both machines should have each other's local IPv4 addresses as their clients' target `server_ip`.
- Both machines should have each other's servers' ports as their clients' target `server_port`.
- Both machines should share a `chunk_size`, `mystery_number`, and `sample_rate` to avoid glitchiness. **CAUTION**: Better compatibility is likely to change this in the future.

## Sending Microphone :studio_microphone: 
To send your microphone data to a server:
- Specify the server's address and port (as given by your server provider) in the `server_ip` and `server_port` fields of `usr/conf/client.json`.
- Initiate a connection to the server by running the client script in `scripts/`.

## Receiving Audio :speaker: 
To receive __all incoming audio traffic__ on your host machine:
- Specify your server's port in the `server_port` field of `usr/conf/server.json`.
- Run the server script in `scripts/`.