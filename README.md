# bolt-trial-consumer

Sandbox consumer for a live trial of [git-bolt](https://github.com/servil-software-factory/git-bolt) `check-pins`
(see [git-bolt#113](https://github.com/servil-software-factory/git-bolt/issues/113)).

- `ci.yml` pins a reusable workflow from [bolt-trial-publisher](https://github.com/smk762/bolt-trial-publisher), whose
  release tags are signed with `git bolt tag -s` (throwaway key, public half in `.github/allowed_signers`), plus
  deliberately old third-party actions so Dependabot opens bump PRs.
- `bolt.yml` runs `git bolt check-pins` read-only: the publisher is verified through its signed tags; third-party
  pins through `# blake3:` comments written by `git bolt pin-workflows`.
- The Dependabot PRs and their `check-pins` results are the evidence for the friction log.
