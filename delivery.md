# Review and stage a binary release

The [candidate workflow](.github/workflows/candidate.yml) runs on a manual request from `main`. The maintainer checks its packages in local virtual machines. A second [workflow](.github/workflows/draft.yml) can create a draft after the review. Neither workflow publishes a release.

The draft workflow checks signatures with the [public release key](ci/release.gpg). Verify its full fingerprint `83D79080661E7F5635B09B93C01E523F29C7FE8E` against the **Arch Linux** entry in the [official package signing fingerprints](https://packages.vtium.org/#signing-keys). Run `gpg --show-keys --fingerprint ci/release.gpg` and stop if any digit differs. Keep this link in the release notes. Never use the disposable keys from the repository tests for a download. Enable immutable releases and protect the packaging tags before the first draft. Keep release credentials out of test jobs.

## The packages

A download installs without the AUR, so it holds `vtium` and everything of this repository that `vtium` depends on: `vtium-console`, `vtium-terminfo`, `vtium-config`, `vtium-tools`, and `vtium-tools-vt`. [`ci/target`](ci/target) lists the recipes, and every check compares the whole list. `vtium-fonts` and `vtium-full` stay on the AUR.

## A new set of packages

Two builds of the same recipe differ in their bytes. A file name must stand for the same bytes in every release, so a package that is built again needs a new name. Whenever a release already holds a file name of the set, raise the `pkgrel` of every recipe in it with one command, and commit the result:

```sh
./bump-release rebuild
```

This is the case for a second set of the same release of vtium, for example with a new release of vtium-config. It is also the case for a new release of vtium while vtium-config or vtium-tools keeps its version. `ci/publish-release` refuses a package whose name another release holds with another digest.

## Build and test

1. Review the recipe and CI changes on `main`. Start `candidate.yml` there. Check the build log for the signed tag and the release verification of each of the three programs, vtium, vtium-config, and vtium-tools. The builder checks the packages in containers. A separate job attests the six packages, `SHA256SUMS`, and `build.json`. The candidate is a temporary Actions artifact. Discard it if a step fails. Rerun the whole workflow for a new attempt.
2. Check out that exact packaging commit in a clean clone. Use the prerequisites from [the native guest instructions](README.md#boot-the-native-packages-and-prepare-a-download). Add an authenticated GitHub CLI with `gh attestation verify`, jq, OpenSSH, and GnuPG. Choose a fresh review directory outside the clone. Supply the previous trusted build and its native version.
3. Run the following command in the packaging repository. `RUN` is the successful candidate workflow run ID from its URL. `VTIUM` points to a local vtium clone with the pinned guest driver. `IMAGE` is the pinned base image.

```sh
ci/delivery review "$RUN" "$VTIUM" "$IMAGE" "$OLD_VERSION" "$OLD_BUILD" "$OUTPUT"
```

The command checks the workflow, successful attempt, commit, and provenance. Each item in `build.json` under `packages` links the native filename to the asset name and digest, and each item under `sources` names a program with its tag and commit. The Arch archive names stay the same. The review command runs `ci/test-native` on exactly those bytes, then checks the new pass marker, image pins, versions, and manifests. The seven serial logs stay in `$OUTPUT/guest`. Review the login, live upgrade, and getty evidence before accepting `$OUTPUT/review/delivery.json`. The receipt records the hashes of the private evidence. GitHub relies on the maintainer's signed approval of that review and cannot replay the private boots.

## Approve the tested files

The release signer supplies detached binary OpenPGP signatures for each package in `$OUTPUT/review`. Each signature adds `.sig` to its file's name. Inspect the candidate checksums and the reviewed key fingerprints on the signing machine. Keep the secret key there. After the maintainer authorizes the release, run the following commands in order. Stop at the first failure.

```sh
ci/delivery approve "$OUTPUT/review" >"$OUTPUT/approval.json" &&
    tag=$(ci/delivery tag) &&
    git tag -s "$tag" -F "$OUTPUT/approval.json" HEAD &&
    git push origin "refs/tags/$tag"
```

The tag identifies one target, architecture, release of vtium, and native revision, the `pkgrel` of the recipe `vtium`. Its SSH signature binds the approval to the recipe commit. The message includes the public detached signatures. When the candidate changes, [raise every `pkgrel` of the set](#a-new-set-of-packages) and repeat the review.

## Stage and verify

Dispatch `draft.yml` on the same commit of `main`. The workflow verifies the signed tag, the original run and attempt, the package hashes, and detached signatures. It attests the complete set and checks every file again before creating a draft. An existing release must match every asset name and digest. A missing or changed file stops the job. Investigate partial uploads by hand. No step overwrites a release.

Review the draft assets before publishing. After publication confirm GitHub marks the release immutable. Download every file from the specific tag to an empty directory and check the detached signatures against the independently confirmed key. Set `KEYRING` to the absolute path of the verified public keyring. Set `RECIPE_COMMIT` to the full commit ID from the verified packaging tag. Check the signatures and attestations before installing anything.

```sh
for f in ./*.pkg.tar.zst; do
    gpgv --keyring "$KEYRING" "$f.sig" "$f" || exit 1
done
sha256sum --check --strict SHA256SUMS || exit 1
for f in ./*; do
    gh attestation verify "$f" -R vtium/vtium-arch \
        --signer-workflow vtium/vtium-arch/.github/workflows/draft.yml \
        --source-ref refs/heads/main --source-digest "$RECIPE_COMMIT" \
        --deny-self-hosted-runners || exit 1
done
```

Serve package downloads from GitHub Releases. Add a website link only after a clean client installs that revision. A package repository needs separate signed indexes, key distribution, and native client tests.

Run `./test-delivery` to exercise the approval checks without network access. It creates temporary keys and substitutes a local GitHub client and guest fixture. It never signs a production tag.

<details>
<summary>𔐏𔐤𔖻𔗔</summary>

<img src="docs/by-the-way.jpg" width="360" alt="A man tips his fedora in front of a wall of hieroglyphs.">

𔐀 𔓯𔑺𔖩 𔗷𔖱𔖪 𔕸𔓯 𔑯 𔗬𔓯

*M’lady. I use Arch, by the way.*

<!-- A modern rebus in Anatolian hieroglyphs. The signs spell DOMINA-na-mi-sa and EGO i-u-zi a-ra-za pa-i ta wa-i. -->
</details>
