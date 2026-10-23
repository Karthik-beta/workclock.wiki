Releases are cut by pushing a `vX.Y.Z` tag. The
[release workflow](https://github.com/Karthik-beta/workclock/blob/main/.github/workflows/release.yml)
then:

1. checks that the tag matches the versions in `Cargo.toml` and `js/package.json`,
   that the tagged commit is on `main`, and that `CHANGELOG.md` has a
   `## [X.Y.Z] - date` section;
2. builds the wheels, the sdist, the npm package and the crate, and checks each one;
3. publishes the Python packages to TestPyPI, after a manual approval;
4. installs the release from TestPyPI with uv on Linux, macOS and Windows;
5. publishes to PyPI, npm and crates.io;
6. installs the release from PyPI with uv on all three systems;
7. creates the GitHub release, with the changelog section as its notes and the
   packages attached.

Running the workflow by hand from the Actions tab does steps 1–4 only. That is
the dry run.

## One-time setup

### GitHub environments

Repository → **Settings** → **Environments** → **New environment**. Create four
environments:

| Environment | Required reviewers | Deployment branches and tags |
|---|---|---|
| `testpypi` | yourself | branch `main`, tag `v*` |
| `pypi` | optional | tag `v*` |
| `npm` | optional | tag `v*` |
| `crates-io` | optional | tag `v*` |

For each: tick **Required reviewers** if wanted and add yourself. Under
**Deployment branches and tags**, choose **Selected branches and tags** and add
the rules in the table. Then **Save protection rules**.

### PyPI and TestPyPI (trusted publishing)

PyPI accepts a *pending* publisher for a project that does not exist yet. On
https://pypi.org/manage/account/publishing/:

1. Under **Add a new pending publisher**, choose the **GitHub** tab.
2. Fill in:
   - PyPI Project Name: `workclock`
   - Owner: `Karthik-beta`
   - Repository name: `workclock`
   - Workflow name: `release.yml`
   - Environment name: `pypi`
3. Click **Add**.

Repeat on https://test.pypi.org/manage/account/publishing/ (a separate
account) with the environment name `testpypi`.

### npm

npm sets trusted publishers per package, so the first release uses a token.

1. On npmjs.com, open your avatar menu → **Access Tokens** → **Generate New
   Token**.
2. Create a granular access token with:
   - a short expiry;
   - **Read and write** permission on packages;
   - **Bypass two-factor authentication** ticked, if your account requires 2FA
     for writes.
3. On GitHub, open **Settings** → **Environments** → `npm` → **Add environment
   secret**, and save the token as `NPM_TOKEN`.

After the first release:

1. On https://www.npmjs.com/package/workclock, open **Settings** → **Trusted
   Publisher** → **GitHub Actions**.
2. Enter owner `Karthik-beta`, repository `workclock`, workflow `release.yml`
   and environment `npm`.
3. Delete the token and the `NPM_TOKEN` secret.

### crates.io

crates.io also sets trusted publishing per crate, so the first release uses a
token.

1. Sign in to crates.io with GitHub.
2. Verify your email under **Account Settings** → **Profile**. crates.io
   requires it before publishing.
3. Open **Account Settings** → **API Tokens** → **New Token**, and create a
   token with:
   - a short expiry;
   - the scopes `publish-new` and `publish-update`;
   - the crate pattern `workclock`.
4. On GitHub, open **Settings** → **Environments** → `crates-io` → **Add
   environment secret**, and save the token as `CARGO_REGISTRY_TOKEN`.

After the first release:

1. On https://crates.io/crates/workclock, open **Settings** → **Trusted
   Publishing**.
2. Add GitHub with owner `Karthik-beta`, repository `workclock`, workflow
   `release.yml` and environment `crates-io`.
3. Change the `crates-io` job to get its token from
   `rust-lang/crates-io-auth-action`.
4. Delete the old token and the `CARGO_REGISTRY_TOKEN` secret.

## Cutting a release

1. In a PR, move the `Unreleased` entries in `CHANGELOG.md` under the new
   version and date, and bump the version in `Cargo.toml` and
   `js/package.json`. Merge it.
2. Run the dry run (**Actions** → **Release** → **Run workflow** on `main`),
   approve the `testpypi` deployment and wait for it to pass.
3. Tag and push the release:

   ```sh
   git tag -a vX.Y.Z -m "workclock X.Y.Z"
   git push origin vX.Y.Z
   ```

4. Approve the `testpypi` deployment, and any others that need approval.
