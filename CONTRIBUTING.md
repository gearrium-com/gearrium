# Contributing to Gearrium

Thanks for taking the time to help. Please read this page before opening a pull request — it explains what we can accept and what we cannot.

## What we accept

Pull requests are accepted **only** for packaging and documentation:

- **Packaging** — deployment manifests, compose files, container definitions, environment templates, upgrade and backup procedures. Repository: [`gearrium-com/gearrium-community-distroless`](https://github.com/gearrium-com/gearrium-community-distroless).
- **Documentation** — guides, corrections, and clarifications. Repository: [`gearrium-com/gearrium`](https://github.com/gearrium-com/gearrium) (this repository) and the docs sources referenced from <https://doc.gearrium.com>.

Good candidates: a compose file that does not start on a supported platform, a broken doc link, an unclear self-hosting step, a missing environment variable description.

## What we cannot accept

**The application core is closed-source. Contributions to the core are not accepted.** That includes source patches, refactors, performance work, and feature implementations aimed at application code, wherever the code is not in a public packaging repository.

If you need a change in the core, the useful path is a **feature request issue** describing the problem and the outcome you need. We track these and route them into the vendor release pipeline.

Please do not open pull requests that:

- copy, vendor, or re-host application source;
- patch image internals at runtime (sidecars that rewrite application files, entrypoint overrides that replace shipped binaries);
- add telemetry, analytics, or network calls to third-party services;
- bundle credentials, tokens, or customer data of any kind.

## How external changes flow

1. **Open a pull request** against the packaging or docs repository, or open an issue in this repository.
2. **Review and merge** happen in that public repository.
3. **The change is exported into a release snapshot**: accepted changes are carried into the next packaged release, so what you contribute is what ships.

Because of step 3, a merged PR is not simultaneously a live change — it lands for users with the next release build. Release notes in the packaging repository state what went in.

## Pull request checklist

- One topic per pull request; keep diffs small and reviewable.
- Describe the problem first, then the change. Link the issue if there is one.
- For packaging changes, state the platform and Docker version you tested on, and paste the command you ran.
- Do not include secrets, internal hostnames, or private addresses — not even as "example" values. Use placeholders such as `example.com` and `192.0.2.10`.
- Match the existing file formatting; do not reformat unrelated lines.

## Reporting bugs and requesting features

Use the issue forms in this repository:

- **Bug report** — for something broken, with reproduction steps and environment.
- **Feature request** — for a capability you need.
- **Questions** — these belong in [Discussions](https://github.com/gearrium-com/gearrium/discussions), not in the issue tracker.

Include your edition (**Community** or **Standard**) in every report. It changes what we can reproduce.

## Security issues

Please do not file security vulnerabilities as public issues. Report them privately through the repository's **Security** tab ("Report a vulnerability"), or contact the maintainers listed in the repository profile. We will confirm receipt and keep you updated on the fix and disclosure timeline.

## Terms

By contributing, you agree that your contribution may be distributed as part of Gearrium releases under the project's terms, and that you have the right to submit it. Use of Gearrium itself is governed by the [Terms of Use](https://www.gearrium.com/legal/terms-of-use).

## Code of conduct

Be direct, be technical, be decent. Disagreement about the work is welcome; hostility toward people is not. Maintainers may close or lock threads that stop being about the work.