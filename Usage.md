Once the program is installed and setup (see [Installation](<>)), simply run the scripts as follows, running batch scripts (`.bat`) on Windows and shell scripts (`.sh`) for Unix:

## Examples :eyes:
**For a LAN pc-to-pc call**:
- Both machines have their server's `server_ip` set to `0.0.0.0`.
- Both machines have each other's local IPv4 addresses as their clients' target `server_ip`.
- Both machines have each other's servers' ports as their clients' target `server_port`.
- It is strongly recommended that both machines have their servers' `relay_audio` to `false`.
- Both machines share a `chunk_size`, `mystery_number`, and `sample_rate` to avoid glitchiness. **CAUTION**: Better compatibility is likely to change this requirement in the future.

**For a group call**:
- The server machine must have its `server_ip` set to `0.0.0.0`.
- The server machine must have its `relay_audio` set to `true`.
- All client machines must connect their clients' `server_ip` to the server machine's public IPv4 if connection is not local.
- All machines share `chunk_size`, `mystery_number`, and `sample_rate` to avoid glitchiness. **CAUTION**: Better compatibility is likely to change this requirement in the future.

## Sending Microphone :studio_microphone: 
To send your microphone data to a server:
- Specify the server's address and port (as given by your server provider) in the `server_ip` and `server_port` fields of `usr/conf/client.json`.
- Initiate a connection to the server by running the client script in `scripts/`.

## Receiving Audio :speaker: 
To receive __all incoming audio traffic__ on your host machine:
- Specify your server's port in the `server_port` field of `usr/conf/server.json`.
- Run the server script in `scripts/`.