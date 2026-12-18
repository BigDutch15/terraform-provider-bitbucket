Bitbucket Terraform Provider
==================

- Website: https://www.terraform.io
- [![Gitter chat](https://badges.gitter.im/hashicorp-terraform/Lobby.png)](https://gitter.im/hashicorp-terraform/Lobby)
- Mailing list: [Google Groups](http://groups.google.com/group/terraform-tool)

<img alt="Terraform" src="https://www.datocms-assets.com/2885/1731373310-terraform_white.svg" width="600px">

Requirements
------------

- [Terraform](https://www.terraform.io/downloads.html) 1.x
- [Go](https://golang.org/doc/install) 1.19 (to build the provider plugin)

Building The Provider
---------------------

Clone repository to: `$GOPATH/src/github.com/terraform-providers/terraform-provider-bitbucket`

```sh
$ mkdir -p $GOPATH/src/github.com/terraform-providers; cd $GOPATH/src/github.com/terraform-providers
$ git clone git@github.com:BigDutch15/terraform-provider-bitbucket
```

Enter the provider directory and build the provider

```sh
$ cd $GOPATH/src/github.com/terraform-providers/terraform-provider-bitbucket
$ make build
```

Using the provider
----------------------

```hcl
terraform {
  required_providers {
    bitbucket = {
      source  = "BigDutch15/bitbucket"
      version = "version-here"
    }
  }
}

# Configure the Bitbucket Provider
provider "bitbucket" {
  username = "GobBluthe"
  password = "idoillusions" # you can also use app passwords
}

# Manage your repository
resource "bitbucket_repository" "infrastructure" {
  owner = "myteam"
  name  = "terraform-code"
}

# Manage your project
resource "bitbucket_project" "infrastructure" {
  owner = "myteam" # must be a team
  name  = "terraform-project"
  key   = "TERRAFORMPROJ"
}
```

Developing the Provider
---------------------------

If you wish to work on the provider, you'll first need [Go](http://www.golang.org) installed on your machine (version 1.11+ is *required*). You'll also need to correctly setup a [GOPATH](http://golang.org/doc/code.html#GOPATH), as well as adding `$GOPATH/bin` to your `$PATH`.

To compile the provider, run `make build`. This will build the provider and put the provider binary in the `$GOPATH/bin` directory.

```sh
$ make build
...
$ $GOPATH/bin/terraform-provider-bitbucket
...
```

To run the same lint checks as CI before each commit, install the [Lefthook](https://github.com/evilmartians/lefthook) git hooks once per clone (config in `lefthook.yml`):

```sh
brew install lefthook golangci-lint markdownlint-cli
lefthook install
```

In order to test the provider, you can simply run `make test`.

```sh
$ make test
```

In order to run the full suite of Acceptance tests, run `make testacc`.

*Note:* Terraform needs TF_ACC env variable set to run acceptance tests

*Note:* Acceptance tests create real resources, and often cost money to run.

```sh
$ make testacc
```

Syncing with upstream
---------------------

This provider is a fork of [DrFaust92/terraform-provider-bitbucket](https://github.com/DrFaust92/terraform-provider-bitbucket). Upstream keeps its dependencies current with Renovate, so syncing is also how this fork picks up dependency and security updates. Sync when upstream publishes a release or merges a security fix, and at least once a month.

1. Add the upstream remote once per clone, then fetch it without its tags, so they don't clash with this fork's release tags:

   ```sh
   git remote add upstream https://github.com/DrFaust92/terraform-provider-bitbucket.git
   git fetch upstream --no-tags
   git fetch origin
   ```

2. See what upstream has that this fork doesn't:

   ```sh
   git log --oneline origin/main..upstream/master
   ```

3. Merge it on a new branch. Use a merge rather than a rebase, so this fork's history stays the same and the next sync starts from this merge:

   ```sh
   git switch -c chore/sync-upstream origin/main
   git merge --no-ff upstream/master
   ```

4. Resolve conflicts:

   - **The same fix on both sides** (this fork sent it upstream, or upstream made it independently): take upstream's version, so the conflict doesn't come back on the next sync.
   - **This fork's own features and fixes:** keep them. If upstream rewrote the same code, take upstream's code and re-apply the fork's change on top, with a test that fails without it.
   - **This fork's own files** (`CHANGELOG.md`, `.github/workflows/release.yml`, this section of the README): keep this fork's version, then copy over any upstream change that still applies, such as an action version bump.
   - **`renovate.json`:** this fork doesn't run Renovate and has deleted the file. If upstream changes it, keep it deleted with `git rm renovate.json`.
   - **`go.mod` and `go.sum`:** take the higher version of each module, then run `go mod tidy`.

   Run `make test` before you commit the merge, so a fork fix that the merge dropped shows up as a failing test.

5. Add a note under `## Unreleased` in `CHANGELOG.md` naming the upstream commit you synced to and the notable changes. Leave the `2.55.0 (DrFaust92/bitbucket)` section as it is: if the merge adds upstream's own changelog lines there, keep this fork's version of that section.

6. Run `go mod tidy -diff`, `make test` and `golangci-lint run ./...`, then open a pull request against `main`. Merge it with **Create a merge commit**, not squash or rebase: those drop the link to upstream's commits, and the next sync would hit the same conflicts again.

7. To release, rename `## Unreleased` to `## <version> (<date>)` in a `chore: release v<version>` pull request, merge it, and push the tag `v<version>`. The release workflow fails if `CHANGELOG.md` has no section for that version.

Keep this fork's own changes in small, separate commits, and offer the ones that aren't specific to this fork to upstream as pull requests. Each one upstream accepts is one less change to carry through every sync.
