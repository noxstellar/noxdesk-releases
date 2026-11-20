# NoxDesk

Computer use for any AI model. NoxDesk is an MCP server that lets a model operate a computer: it takes screenshots,
positions the cursor, clicks (left and right) and types characters or text. It runs on the machine it controls and
speaks MCP over stdio, so the screenshots never leave that machine.

The compiled binaries are distributed here. The source repository stays private.

## Status

In development. No release has been published yet.

- macOS first, then Linux, then Windows.
- One command-line program with no window: an MCP server for any MCP client.

## Safety, designed in from the first version

- Every input action is logged before it happens.
- A stop file halts all input at once.
- Text read from the screen is marked untrusted.
- Passwords are typed only from the caller's own secret store, and are never logged or returned.

## License

See [LICENSE](LICENSE). The licence terms for the binaries are published here with the first release.
