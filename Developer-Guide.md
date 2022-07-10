# Workspaces
ifctool has 2 workspaces, ```lib``` and ```tool```.  Workspaces are a feature of npm, that allows multiple sub-packages to be maintained and sync'd with each other.  In our case, tool depends on lib.

## Tool
```tool``` is the wrapper around lib to make a command-line tool that parses flags, reads a local file, prints results to stdout and stderr, and yields a return code for success or error

## Lib
```lib``` is the core functionality of ifctool. It's based on [web-ifc](https://github.com/tomvandig/web-ifc) and adds functionality we find missing in web-ifc.

### Exports
```lib``` exports are defined in lib/src/index.js, which simply re-exports all top-level exports from lib/src/Ifc.js.  Maybe this should change to explicitly name exports for a more stable API.