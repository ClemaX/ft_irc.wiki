Currently the `ServerConfig` handles following entries:
- `NETHOST`: IRC-network host
- `NETPASS`: IRC-network password
- `NETPORT`: IRC-network port
***
- `PORT`: IRC-server listen port 
- `PASS`: IRC connection password
- `MOTD`: Message of the day
***
- `HOSTNAME`: IRC-server hostname

***

All values default to an empty string, except `HOSTNAME` which defaults to `::`.

The constructor can either be called with a filename, an input stream, or command line arguments.
If no arguments are specified, the configuration file is loaded from the default path `ircserv.conf`.

### Example hostnames:
- `z3r8p5.42lyon.fr`
- `localhost`
- `127.0.0.1`
- `0.0.0.0`
- `::`
- `::1`