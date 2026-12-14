# bolt-trial-consumer

Sandbox consumer for a live trial of [git-bolt](https://github.com/servil-software-factory/git-bolt) `check-pins`
(see [git-bolt#113](https://github.com/servil-software-factory/git-bolt/issues/113)).

- `ci.yml` pins a reusable workflow from [bolt-trial-publisher](https://github.com/smk762/bolt-trial-publisher), whose
  release tags are signed with `git bolt tag -s` (throwaway key, public half in `.github/allowed_signers`), plus
  deliberately old third-party actions so Dependabot opens bump PRs.
- `bolt.yml` runs `git bolt verify pins` read-only (git-bolt v2, `592efa73`). `.bolt/policy` requires signed tags for
  the publisher and lock entries for third-party actions; `.bolt/pins.lock` is written by `git bolt lock`.
  The signer list is plain git config (`gpg.ssh.allowedSignersFile`).
- History: the first runs of PRs #1 and #2 used inline `# blake3:` comments (git-bolt `81bb18da`), which broke
  Dependabot's version-comment updates; then `.bolt.lock` (`3f97e196`, git-bolt#129); now v2.
- The Dependabot PRs and their check results are the evidence for the friction log on git-bolt#113.
