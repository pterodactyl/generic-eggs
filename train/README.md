# Train Language Generic

This egg is designed to run any program written in [Train](https://trainlang.xyz), from a Git repository or from uploaded files. Without either, it starts with a small sample website.

The install script downloads the Train compiler from its [GitHub releases](https://github.com/cachenetworks/Train/releases) and checks its checksum. Reinstall the server to update the compiler. Train is available for x86-64 machines only.

## Configuration

The server will be stuck as `starting` until the egg Start Configuration is modified. Change `change this part` to a text that your program prints when it is ready.

```json
{
  "done":[
    "change this part",
    "The website is open on port"
  ]
}
```

The project needs its `manifest.freight` in the main folder. It is built at every start, which can take a minute for a large program.

If you use an access token, it is kept in `.git/config` on the server so that Auto Update can pull.

## Server Ports

A program that listens can read its port from the `PORT` environment variable, which is set to the primary allocation. A program that does not listen needs no port.
