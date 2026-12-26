# VTium for Arch Linux

For direct downloads, run `gpg --show-keys --fingerprint ci/release.gpg` and compare the full fingerprint with the **Arch Linux** entry in the [official package signing fingerprints](https://packages.vtium.org/#signing-keys). Stop if they differ. Verify the detached signature on each package. See the [release checks](delivery.md).

This repository is the Arch Linux packaging of [vtium](https://github.com/vtium/vtium), a terminal for the Linux console that draws through KMS/DRM. Each directory holds one recipe, a `PKGBUILD` and the files beside it. Eight of them are published on the AUR (Arch User Repository) under the directory's name: `vtium`, `vtium-git`, `vtium-config`, `vtium-tools`, `vtium-terminfo`, `vtium-terminfo-git`, `vtium-fonts` and `vtium-full`. vtium keeps this repository as its submodule `packaging/arch`. vtium's [docs/install.md](https://github.com/vtium/vtium/blob/main/docs/install.md) says how to install the packages and give vtium a VT, and the comments in each `PKGBUILD` say what the package installs and how it builds.

## The recipes

| Directory | What it builds | What it builds from |
|---|---|---|
| `vtium/` | the console alone, for a desktop or laptop, with the features `images logind gpu bidi libseat filters scroll-pan split session-processes`, where `filters` draws a look's effects, `scroll-pan` scrolls faster on the CPU, `split` runs most of vtium without root and `session-processes` reads each console's programs' output in a process of its own, and the GPU path on by default | a release: the tag `v0.1.0-alpha.18`, checked against the maintainer's signature |
| `vtium-git/` | the same console | the tip of vtium's `main` |
| `vtium-minspec/` | vtium's smallest console, with no feature | the same release tag |
| `vtium-minspec-git/` | the same console | the tip of `main` |
| `vtium-minspec-gpu/` | the smallest console with the feature `gpu`, and the GPU path off by default | the same release tag |
| `vtium-minspec-gpu-git/` | the same console | the tip of `main` |
| `vtium-terminfo/` | vtium's terminfo entry `xterm-vtium`, which each console built from a release depends on | the same release tag |
| `vtium-terminfo-git/` | the same entry, for the `-git` consoles | the tip of `main` |
| `vtium-fonts/` | the frits (font set files) and layers of vtium's catalog that no console package installs, under `/etc/vtium/fonts/<category>/` and `/etc/vtium/fonts/layers/`, and the fonts they name: it depends on Arch's font packages, lists Noto Sans CJK and the Nerd Fonts builds as optional dependencies, and carries pinned copies of Px437 IBM VGA 9x16, Glass TTY VT220, Tiny5 Mono and Unscii-8, which Arch does not package, in `/usr/share/fonts/vtium/`, with their license texts and a notices file. It converts Unscii-8 to BDF with upstream's own script | the same release tag |
| `vtium-config/` | the configuration tool that `vtium config` opens, with its short name `vtcfg`, its completion scripts and its man page. It depends on `vtium` from 0.1.0-alpha.19 on, whose font helper it starts | a release of [vtium-config](https://github.com/vtium/vtium-config): its signed tag, and the crates in the release's vendor archive |
| `vtium-tools/` | two packages. `vtium-tools` holds small programs that run in any terminal, with `vtium-clipboard` and `vticlip`, and depends on nothing of vtium's. `vtium-tools-vt` holds only their short name, the link `/usr/bin/vt`, because another program may own that name | a release of [vtium-tools](https://github.com/vtium/vtium-tools), in the same way |
| `vtium-full/` | the metapackage that installs everything and builds nothing of its own. It depends on `vtium`, which depends on `vtium-terminfo`, and on `vtium-fonts`, each at least at its own version. It also depends on `vtium-config`, `vtium-tools` and `vtium-tools-vt`, at any version. `kbd` and `kmscon-terminfo` stay optional dependencies of `vtium` | no source: it carries the version of the same release tag |

The four minspec recipes are never published on the AUR, because they are build options of `vtium` rather than packages of their own. `ci/unpublished` names them, and the build still builds and checks them. In `vtium/`, `VTIUM_FEATURES= makepkg` builds the minspec console and `VTIUM_FEATURES=gpu makepkg` the minspec console with the GPU path, each with the `vtium` recipe's dependencies, frits and build settings.

`vtium-config` and `vtium-tools` each follow the releases of their own repository, and build with no network. makepkg downloads the signed tag and the release's vendor archive, which holds the source of every crate. The recipe checks the tag's signature, and makepkg checks the archive's SHA-256. The recipe's `_tag` and that SHA-256 come from `./bump-release`. Until the first release, `_tag` is `v0` and the SHA-256 is all zeros, and `aur-publish` refuses the recipe.

`_vt_package` in `vtium-tools/PKGBUILD` decides where `/usr/bin/vt` goes. Set it to `no` and `vtium-tools` holds the link itself, and takes the place of `vtium-tools-vt`.

From 0.1.0-alpha.10 on, every console package installs vtium's own font files: Terminus, Unifont and Cullet Mono. Each console recipe downloads the font sources that vtium pins, and makepkg checks their SHA-256 before the build. The recipe then builds Cullet Mono from those sources with FontForge, so FontForge is a build dependency. vtium's tools find every font source in place, so they download nothing.

The maintainer signs each release tag with an SSH key, and each release recipe that builds from the tag carries its public key in `allowed_signers`, beside its `PKGBUILD`; `vtium-full` builds nothing, so it has neither. The recipe's source lists the file with its SHA-256, so makepkg checks it and links it into `$srcdir`. The AUR refuses a `keys/` directory that holds anything but PGP keys in `keys/pgp/`, so the file stays out of `keys/`. The recipe's `prepare()` runs `git verify-tag` on the tag against that file alone, and stops the build unless the tag carries a good SSH signature by that key. makepkg checks only PGP signatures, so the source carries no `?signed`, and you import no key. git checks the signature with `ssh-keygen`, so `openssh` is a build dependency. A release recipe's `pkgver` is its tag without the `v` and without the hyphen before a pre-release, so `v0.1.0-alpha.6` is `0.1.0alpha.6`, which pacman sorts before `0.1.0`.

## What a console package does to your VTs

A VT, or virtual terminal, is one of the full-screen text screens the Linux kernel keeps beside a desktop. When you first install a console package, its install script runs `vtium console enable --direct --all`. That gives vtium every free VT in direct mode, which is every VT that no display manager, greeter, graphical session or kmscon holds. systemd then starts vtium at boot on each of those VTs, in place of its getty, so vtium holds each of them open from boot. With a display manager enabled, VT 1 stays the display manager's. The script starts nothing now, so the change takes effect at the next boot. The install message shows what `vtium console` did, and names each VT it left alone and why.

vtium runs on a VT in one of two modes. In direct mode, which the install turns on, vtium opens the screen and the keyboards itself, and each login at its prompt gets an active session, as a login at a getty does. In seat mode, vtium takes the screen, the keyboards and VT switching from logind through libseat, and each login gets a session with no seat. polkit treats that session as inactive, and udev gives it no devices, such as sound cards. Seat mode is your choice, on a console built with the features `libseat` and `logind`, as `vtium` and `vtium-git` are: `sudo vtium console enable --seat --all` moves every VT vtium holds to seat mode, and `vtium console enable` with no mode changes nothing and says which mode fits your machine and why. vtium's install guide describes both, in [Direct mode and seat mode](https://github.com/vtium/vtium/blob/main/docs/install.md#direct-mode-and-seat-mode).

`vtium console` refuses to change anything while kmscon holds the template link `/etc/systemd/system/autovt@.service`, while `loginctl` cannot say which sessions run, and on a machine not booted with systemd, such as a chroot. The install still succeeds. Its message then says that vtium claimed no VT, gives the reason, and names the command to run once the reason is gone, `sudo vtium console enable --direct --all`.

An upgrade changes no VT. On a machine that an earlier install claimed through the template link alone, vtium does not start at boot on VTs 2 to 5. The upgrade's message then names those VTs and the command that starts vtium at boot there, `sudo vtium console enable --direct --all`, and `vtium console status` names them too.

An upgrade also runs `vtium activate-shipped`, which activates the resources the new version ships and the one before did not, such as a new shader. It changes `/etc/vtium/batch.conf` only when that file exists, keeps the earlier file as `/etc/vtium/batch.conf.bak`, and leaves a resource you deactivated inactive. Without `batch.conf`, vtium already uses every resource it ships.

From 0.1.0-alpha.19 on, vtium-config and vtium-clipboard are in packages of their own, `vtium-config` and `vtium-tools`. An upgrade from an earlier version removes the two programs with the old files of `vtium`, leaves your settings in `/etc/vtium` as they are, and says in its message how to install `vtium-config`.

You can choose otherwise at any time:

```sh
vtium console status                    # what each VT runs
sudo vtium console disable --all        # take every VT back
sudo vtium console enable --direct 3    # then give vtium VT 3 alone
sudo systemctl start vtium@tty3.service
```

The `systemctl start` line starts vtium on VT 3 now, and stops the getty there. Run it from another VT or over ssh, once no session on VT 3 needs to survive. Without it, vtium starts on VT 3 at the next boot. vtium's [install guide](https://github.com/vtium/vtium/blob/main/docs/install.md#giving-vtium-a-vt) gives the full rules.

### Sharing VTs with kmscon

kmscon and vtium can each keep VTs of their own on one machine. A VT's own link, `/etc/systemd/system/autovt@ttyN.service`, wins over the template link. `vtium console enable --direct N` refuses a VT that kmscon holds, so to give that VT to vtium, disable `kmsconvt@ttyN` there first. To give kmscon back a VT that vtium holds, run `sudo vtium console disable N` and then link the VT to kmscon. To move from kmscon to vtium on every VT, take the template link back from kmscon, then run `sudo vtium console enable --direct --all`. vtium's install guide gives each step, in [Sharing VTs with kmscon](https://github.com/vtium/vtium/blob/main/docs/install.md#sharing-vts-with-kmscon) and [Moving from another DRM/KMS VT](https://github.com/vtium/vtium/blob/main/docs/install.md#moving-from-another-drmkms-vt).

### Removing vtium

Before the package's files go, its removal script runs `vtium console disable --all`, which gives back the template link and the gettys that the claim took. It stops nothing, so a vtium that runs keeps its VT until it stops or the machine restarts. The removal message names each vtium that still runs. pacman removes a console package that another one replaces in the same way, so the new package then claims the free VTs again when it installs.

When `vtium console disable --all` cannot give a VT back, the removal still succeeds, and the message at its end names each link to vtium's units, `vtium@.service` and `vtium-seat@.service`, that is left. A left link names a unit that no longer exists, so logind starts nothing on that VT. For each link, the message gives the `sudo rm` line that removes it, and the line that enables that VT's getty at boot again. Then run `sudo systemctl daemon-reload`.

## How a new release reaches the AUR

The watcher, `.github/workflows/update.yml`, looks for a new release of vtium, vtium-config and vtium-tools every day, and at once when this repository gets a `repository_dispatch` event of type `vtium-release`, `vtium-config-release` or `vtium-tools-release`. Each program gets a pull request of its own. When vtium has published a release newer than the tag the release recipes build, `./bump-release` moves `vtium`, `vtium-full`, `vtium-minspec`, `vtium-minspec-gpu`, `vtium-terminfo` and `vtium-fonts` to that tag together. In the same change, `./bump-release` moves the `pkgver` of each `-git` recipe to the version its `pkgver()` prints for a build of the tag's commit, such as `0.1.0alpha.8.r0.gfc6ccc6`. The AUR shows that `pkgver` for a `-git` package, and a build from a later commit on `main` sorts after it. `./bump-release git-recipes` moves the `-git` recipes the same way to the tag the release recipes build now. The watcher opens a pull request from the branch `bump/vtium-release`, `bump/vtium-config-release` or `bump/vtium-tools-release` and queues it to merge. It takes pre-releases too, while `bump-release` sets `include_prereleases=yes`. GitHub makes and signs the commit for `ci/open-bump`, so it shows as verified, with the owner of `BUMP_PAT` as its author. The build, `.github/workflows/build.yml`, builds every recipe in a clean Arch container for each pull request, lints the packages with namcap, and runs `aur-publish --dry-run` and the tests. Its check `gate`, which main's branch rule requires, lets the pull request merge. On main, the build's job `publish` compares each published recipe with its AUR repository and runs `aur-publish` for each one the AUR is behind on or does not have yet, so a run publishes what an earlier run missed. The consoles, `vtium-config` and `vtium-tools` go first, `vtium-fonts` and the terminfo recipes after them, and `vtium-full` last, and `publish` pushes no recipe whose dependencies in this repository cannot follow it in the same run. When a push fails, `publish` also holds back each later recipe that depends on it. The watcher needs the secret `BUMP_PAT` and publishing needs the secret `AUR_SSH_KEY`, and each job stops with an error when its secret is missing.

`vtium-config` and `vtium-tools` release at times of their own. `./bump-release vtium-config` and `./bump-release vtium-tools` each look at the releases of that repository and move its recipe alone. Each one also writes the SHA-256 of the release's vendor archive into the recipe. The SHA-256 comes from the release's `SHA256SUMS`, after `gh attestation verify` has checked that the repository's own release workflow made that file from the tag's commit. The recipe's `url` names the repository. The watcher runs all three commands. While a program has no release yet, its run says so in a notice and changes nothing.

### The Arch that CI builds on

The build runs every job that calls pacman in one pinned Arch, so a package that Arch ships later cannot turn a green build red. Each job's container image is `archlinux:base-devel@sha256:...`, named by digest, and each job's first step points pacman at the [Arch Linux Archive](https://archive.archlinux.org/) on the date `ARCH_ARCHIVE_DATE`, which `build.yml` sets once, before its first pacman call. The date is the one vtium's Cullet Mono container uses, so both build FontForge 20251009-5 against woff2 1.0.2-7.

To move to a newer Arch, make the change in a commit of its own, so that a red build points at the move:

1. Choose the date: a day of the Arch Linux Archive that is at least a few days old, so that every mirror of the day's repositories is complete. Set `ARCH_ARCHIVE_DATE` to it, written `YYYY/MM/DD`.
2. Choose the image: the newest dated `base-devel-YYYYMMDD.0.N` tag of the `archlinux` image on Docker Hub that is not later than the date. Read its digest from the tag's page on Docker Hub or with `docker buildx imagetools inspect archlinux:base-devel-YYYYMMDD.0.N`, and replace the digest in each of the three `image:` lines. The image is older than the archive date, so the job's `pacman -Syu` brings the packages to that date and no further.
3. Check that `make cullet-mono` still builds with the new pair, and that every recipe builds.

To hold a bump for review, add an empty file `ci/<recipe>/.no-auto-merge`: the watcher still opens the pull request, which then waits for the maintainer to merge it. The file holds only the pull request of the program that the recipe belongs to. The watcher turns off the auto-merge of a held pull request, and it leaves an open bump pull request alone when it already proposes the newest tag or carries a commit the watcher did not write, so a commit pushed onto it stays. The files that only CI reads live under `ci/`, because `aur-publish` pushes a recipe's whole directory to the AUR.

## Checking the binary packages locally

The [candidate and draft workflows](delivery.md) stage downloads separately from AUR recipes.

`yay vtium` builds the AUR recipe from source. To test a binary install, run the following commands from this checkout on x86_64 Linux. Use an ordinary user with Docker access, Git, OpenSSH, curl, GNU tar, zstd, and a GitHub CLI that supports `gh attestation verify`.

```sh
./test-binaries
ci/build-binaries /tmp/vtium-arch-trial
```

Choose a new directory for each build. The script checks the signed upstream tag, release checksums, and GitHub attestations for the source archive, dependency list, and vendored crates. It runs the committed `vtium` and `vtium-terminfo` recipes in an offline Arch container. The recipes compile the signed Git tree and check the font sources. To reuse a local clone or downloaded files, set `VTIUM_ARCH_REPO` to the clone's absolute path or `VTIUM_ARCH_SOURCES` to a directory of release and font archives. The checks also apply to cached files.

The build keeps the two unsigned packages and `SHA256SUMS` in `pkgs/`, with the input revisions and logs in the build directory. Nothing is published. After `namcap` checks the packages, a fresh Arch container installs them with pacman and removes them. The test checks that the installation needs no compiler, claims no VT, and supplies the expected version, features, configuration, units, accounts, fonts, terminfo, and notices of the crates. Boot and live upgrade tests need a VM.

To repeat the install and removal checks on the same files, run `ci/check-binaries /tmp/vtium-arch-trial/pkgs`. Use packages you built locally. The checksums detect changes between steps and carry no signature.

### Try a signed pacman repository offline

After the build above, keep Docker's local images and run the following check. Pass the build directory, one level above `pkgs/`. Use only a build you made yourself. The check runs the local image named in `builder.id` and uses the Arch packages cached in that image.

```sh
ci/check-binaries --signed /tmp/vtium-arch-trial
```

The check runs three disposable containers with no external network. The first makes disposable OpenPGP keys in memory and signs two copies of the same package pair. It sends the public keys, repositories and Arch dependency cache to a test server. The server and a clean Arch client share a loopback interface. The test never imports a key on your computer, publishes a repository, or changes the files in `pkgs/`.

The clean Arch client first checks eight failures on a file mirror. It rejects an untrusted signer, an unsigned database, an altered database, unsigned packages with a signed database, and a modified package. It also rejects a database signed before the signer's key expired, a successor key imported without trust and the original key after retirement.

The signer sets the time only for the commands that make the expired fixture in a separate key directory. The client keeps its normal clock. The trial checks key expiry. A policy for the age of an otherwise valid database on a public mirror is still open.

For a planned handover, the client trusts the successor after checking that import alone was insufficient. It refreshes with each signer during the overlap and compares the cached database to the selected repository. It removes the first key with `pacman-key --delete`, checks the refusal and retries with the successor. This exercise uses a disposable pacman keyring. A public handover needs independent verification of both fingerprints.

### Check the HTTPS redirects

The same test uses [a local HTTPS server](ci/serve-redirects) to simulate the repository, GitHub Releases and the asset store. Only the disposable client trusts the test certificate. The repository serves the signed database. Requests for each package and detached signature follow two redirects to a separate asset. A missing signature route must stop the download even with a signed database.

Pacman 7.1 [examines the final URL](https://gitlab.archlinux.org/pacman/pacman/-/blob/v7.1.0/lib/libalpm/dload.c#L614-642) before requesting the signature. When the last path component contains `.pkg`, pacman appends `.sig` to the entire final URL. A query such as `?token=test` becomes `?token=test.sig`, and the download fails. The GitHub release we checked used an opaque asset ID in the path and put the filename in the query. With this layout pacman asks the original repository for the signature. Keep the exact package and signature routes together.

The client installs `vtium/vtium` by name with its dependency `vtium-terminfo` using the built-in downloader and an empty cache. The test checks both redirects for each of the four files, compares the downloaded packages to the build's `SHA256SUMS`, and checks installation and removal.

Repeat the install and upgrade against the approved public files from a fresh client before offering a subscription. GitHub can change its redirect layout. If pacman cannot retrieve the signatures, keep the verified direct downloads available and hold the subscription.

### How the repository works

These steps describe the trial. The trial uses a local repository and disposable keys. For the public signing key, see [binary release verification](delivery.md). The SSH key on the upstream Git tag authenticates the source. Pacman uses OpenPGP to verify what it downloads.

1. The signer starts in a new staging directory with the tested package pair. It verifies the digests before signing. For each package it runs `gpg --local-user "$key" --detach-sign "$pkg"`, where `key` holds the full signing fingerprint.
2. The signer runs `repo-add --include-sigs --sign --key "$key" vtium.db.tar.gz ./*.pkg.tar.zst`. Keep the database, file list, short names such as `vtium.db`, packages, and all signatures together. See [repo-add(8)](https://man.archlinux.org/man/repo-add.8.en).
3. The disposable client imports the trial public key with `pacman-key --add trial.gpg` and trusts its fingerprint with `pacman-key --lsign-key "$key"`. This trial supplies the key and fingerprint together. For a real installation, verify the full fingerprint independently before granting trust. That trust applies across the pacman keyring. See [pacman-key(8)](https://man.archlinux.org/man/pacman-key.8.en).
4. The client appends the following section to its own `/etc/pacman.conf`. The path exists only in the client container. Both the database and the packages require trusted signatures. See [pacman.conf(5)](https://man.archlinux.org/man/pacman.conf.5).

```ini
[vtium]
SigLevel = Required TrustedOnly
Server = file:///tmp/repo
```

With that repository available, an administrator can run `pacman -Syu vtium/vtium` to upgrade the system and install the console. Later `pacman -Syu` runs include updates from the repository. The trial refreshes the database separately so it can check failures before installation. Only the console and terminfo are in the trial. The AUR still provides source recipes.

### Boot the native packages and prepare a download

Use the two build directories from `ci/build-binaries`. Keep the older pair and its original checksums. This example upgrades Alpha 11 to the candidate version in `vtium/.SRCINFO`. Set `VTIUM` to a local clone of vtium/vtium containing the [pinned driver](https://github.com/vtium/vtium/tree/ad59f958fe22c82c3e87e56376a211a74ea49aed/tools/tier3/native). The script extracts that commit without changing the checkout. The pin is independent of the packaged source and its vendored dependencies.

Use Linux x86_64 with KVM, rustc, Python 3.11 or newer, QEMU, and xorriso. The guest uses the tier 3 Arch image from `make tier3-image`. Set `IMAGE` to the prepared base qcow2. The two lines of `ci/native/image.sha256` pin the prepared overlay and its pristine backing file respectively. An independently provisioned overlay can have a different digest. Review the new base and record its approved pin in the recipe before using it.

```sh
out=$(mktemp -d)
ci/test-native "$VTIUM" "$IMAGE" 0.1.0alpha.11-1 "$OLD_BUILD" "$NEW_BUILD" "$out/guests" &&
    ci/prepare-download "$NEW_BUILD" "$out/guests" "$out/download"
```

The two disposable guests use pacman without a network. They test a clean installation, upgrade under a running shell, saved look and font, UK keyboard, removal, and login after reboot. A failed boot leaves logs in the output directory. Repeat with a fresh directory. The existing container test checks signatures separately.

Use a trusted build and test directory. The second command checks the run ID and candidate revision, copies only the tested package pair, checks the copies against both manifests, and writes a checksum list and install instructions. It creates a local directory for review. Keep the guest disks private. Sign the exact files and verify the public download before listing it in the release notes. These commands have no upload step.

Run `./test-prepare-download` to check a missing pass, a stale run ID, a changed package, and a mismatched manifest without booting a guest.

## Rehearsing the packages before a release

`ci/build-suite` builds the recipes from commits that have no release yet, and `ci/check-suite` installs the result. Neither one publishes anything. Both need Docker, and the first also needs Arch Linux and cargo. Name a clone of each repository. Its `HEAD` stands in for the next release:

```sh
VTIUM_TREE=../vtium VTIUM_CONFIG_TREE=../vtium-config VTIUM_TOOLS_TREE=../vtium-tools \
    ci/build-suite /tmp/vtium-suite
ci/check-suite /tmp/vtium-suite /tmp/published
```

`ci/build-suite` makes the release files as each repository's release workflow does, signs a tag with a scratch key, and lets `./bump-release` write the tag and the checksums into a copy of the committed recipes. Each recipe then builds with no network, in a container that holds only the packages it names, and `namcap` checks the packages. `ci/check-notices` then checks that each package with a compiled program carries `crate-notices.txt`, the copyright notices of the crates that its programs link. Name recipes after the directory to build only those. The trial version is the present release's with `.90` after it, which `vercmp` sorts after that release and before the next.

`ci/check-suite` runs each scenario of [`ci/suite-runtime`](ci/suite-runtime) in a clean container: the console alone, everything through `vtium-full`, an upgrade that keeps changed settings, and a machine where another package owns `/usr/bin/vt`. The second folder holds the published packages to upgrade from: `vtium` and `vtium-terminfo` from the [releases of this repository](https://github.com/vtium/vtium-arch/releases), and your own builds of the published `vtium-fonts` and `vtium-full` recipes.

## Publishing and testing by hand

`aur-publish` pushes one recipe's history to its AUR repository under the SSH key of whoever runs it, and its header lists every check it makes first. The history is the one `./aur-history DIR` prints: the recipe's own history, split out of this repository, with `keys/ssh/` left out of the commits from 4250b3c on that held it. The commits the AUR already holds stay the same, so each push is a fast-forward. `aur-publish` refuses any commit that the AUR's rules for a commit's tree refuse, so `--dry-run` shows such a failure before a push. Publish `vtium` before `vtium-terminfo`, and `vtium-git` before `vtium-terminfo-git`, since the console recipes built the terminfo packages before those had recipes of their own. Publish `vtium-config` after `vtium`, and `vtium-full` last, so that the AUR never offers either before the packages it depends on.

```sh
./aur-publish --dry-run vtium-git   # runs every check and prints the push
./aur-publish vtium-git             # pushes
./test-aur-publish && ./test-tag-signature && ./test-install-messages && ./test-bump-release && ./test-open-bump && ./test-publish-aur
```

Before you commit a change to a `PKGBUILD`, make its `.SRCINFO` again with the build variables unset: `env -u VTIUM_GIT_URL -u VTIUM_GIT_BRANCH -u VTIUM_FEATURES makepkg --printsrcinfo > .SRCINFO`.

## License

The PKGBUILDs and the files in this repository are under the MIT license, as vtium is. Each recipe's directory carries the license, so each AUR repository does too.
