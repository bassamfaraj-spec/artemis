# Security policy

This repository is a fork of [google/artemis](https://github.com/google/artemis)
maintained by its owner.

## Reporting a vulnerability

Do not open a public issue for a security problem. Use GitHub's
**Report a vulnerability** button on this repository's Security tab if it is
enabled; otherwise contact the repository owner through GitHub and share details
privately.

If the problem is in upstream code that this fork has not changed, report it to
the upstream project as well, following its own security instructions.

## Secrets

Never commit API keys, tokens, or `.env` files. `.env.example` lists the
variables the project reads, with placeholder values only. The deterministic
test suite runs without any real credentials.
