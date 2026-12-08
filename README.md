# arrow-vouched

Shared [vouch](https://github.com/mitchellh/vouch) contributor registry (`VOUCHED.td`) for Apache Arrow repositories.

## How it works

First-time contributors are vouched once here and can then open pull requests across participating Apache Arrow repositories.

- **Vouch the thread author**: comment `/vouch` on an issue, pull request, or discussion.
- **Vouch a specific participant** (in threads with multiple contributors): comment `/vouch @username [reason]`.
- **Remove a vouch**: comment `/unvouch` or `/unvouch @username`.
- **Denounced entries (`-username`)**: automated `/denounce` commands are disabled; `-handle` entries are reserved for manual PMC Code of Conduct decisions.
