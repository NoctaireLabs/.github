## Noctaire Labs

A small software company that builds its own products and does not fund them with your attention.
No ads, no trackers, and nothing to consent to.

Anyone can write a line like that, so we try to make each one checkable.
[Our principles](https://noctairelabs.org/principles) list seven commitments, and six of them come with a command you can run to confirm it yourself.
The seventh is marked as a promise, because that is all it is.

### What we ship

- **[Inkbound](https://inkbound.chat)**: an AI roleplay app where characters stay consistent and remember what happened across long sessions.
  Its Content Security Policy allows scripts only from our own origin, so an ad network could not load even if someone added the code:
  `curl -sI https://inkbound.chat | grep content-security-policy`
- **[noctairelabs.org](https://noctairelabs.org)**: the company site. No JavaScript at all, enforced by `script-src 'none'` in its headers.

Most of our code is private today. When we open a project, it comes here.

### How we work

- We use AI for writing code, with a person directing and reviewing every change.
  We do not ship AI-generated art.
- Training on your data is off by default and only ever switched on by you.
- When we get something wrong, we say so. See [the parts we do badly](https://noctairelabs.org/principles#bad-news).

### Contact

- Security issues: see our [security policy](https://github.com/NoctaireLabs/.github/blob/main/SECURITY.md). Please do not open a public issue.
- Everything else: [noctairelabs.org](https://noctairelabs.org)
