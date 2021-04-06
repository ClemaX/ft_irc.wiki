# Dependencies
To compile `ircserv` you first need to install a c++ compiler, GNU `make`, as well as the `openssl` library and headers.

### macOS
Using `brew`:
```sh
brew install openssl
brew link openssl
```

If brew is not yet installed on your system, execute:
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

# Compilation
`ircserv` can be built using the command `make`.

The c++ compiler can be specified using `make CXX=<compiler>`.

# Configuration
The default configuration file is named `ircserv.conf`.

You can specify entries using the following syntax: `[KEY]=[VALUE];`.

