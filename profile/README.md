## Noctaire Labs

A small software company that builds its own products and does not fund them with your attention.
No ads, no trackers, and nothing to consent to.

Anyone can write a line like that, so we try to make each one checkable.
Our [principles](https://noctairelabs.org/principles) say what we commit to.

### What we ship

- **[noctairelabs.org](https://noctairelabs.org)**: the company site. It runs no JavaScript at all, and its headers make the browser enforce that:
  `curl -sI https://noctairelabs.org | grep -i content-security-policy` shows `script-src 'none'`.

Most of our code is private today. When we open a project, it comes here.

### How we work

- We use AI for writing code, with a person directing and reviewing every change.
  We do not ship AI-generated art.
- Training on your data is off by default and only ever switched on by you.
- When we get something wrong, we say so. See [the parts we do badly](https://noctairelabs.org/principles#bad-news).

### Contact

- Security issues: see our [security policy](https://github.com/NoctaireLabs/.github/blob/main/SECURITY.md). Please do not open a public issue.
- Everything else: [noctairelabs.org](https://noctairelabs.org)
