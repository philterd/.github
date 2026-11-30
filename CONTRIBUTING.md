# Contributing to Philterd projects

Thank you for contributing. This is the default guide for every Philterd repository that does not have its own `CONTRIBUTING.md`.

- Open an issue in the project's repository before starting a large change, so the approach can be agreed first.
- Keep a pull request to one change, with tests where the project has them, and update the project's documentation when behavior changes.
- Report security issues privately, as described in [SECURITY.md](SECURITY.md), not in a public issue.

## Licensing and sign-off

Each project's license is in its repository's `LICENSE` file; most Philterd projects are Apache 2.0. Contributions are accepted under the license of the repository they are made to.

Every commit in a pull request must be signed off under the [Developer Certificate of Origin](https://developercertificate.org/) (DCO), which certifies that you wrote the change or otherwise have the right to submit it under the project's license. Sign off with `git commit -s`, which adds a line with your name and email to the commit message:

```
Signed-off-by: Jane Doe <jane.doe@example.com>
```

To sign off commits already on your branch, run `git rebase --signoff main` and force-push the branch. A required check on each pull request verifies the sign-off.

### Contributor License Agreement

Contributors also sign the [Philterd Individual Contributor License Agreement](https://github.com/philterd/.github/blob/cla-v1/CLA.md) (ICLA). In repositories that collect it, a bot comments on your first pull request with how to sign: post the comment it gives, exactly as written. One signature covers every Philterd repository, and the pull request cannot be merged until everyone who committed to it has signed.
