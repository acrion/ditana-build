# ditana-build

The pipeline that builds the [Ditana](https://ditana.org) package repository:
a number of packages, rebuilt from their upstream sources, signed, and published only as
a complete set.

Every run is recorded and published at
**[ditana.org/builds](https://ditana.org/builds/)** — including the runs that
shipped nothing. The underlying records are plain JSON under
[`/build-history/`](https://ditana.org/build-history/index.json).

## Where this comes from

This predates Ditana’s first release. It began around 2023 as a single shell script that built a few packages, and it grew the way such scripts grow: every problem that arose once was answered with a few more lines, until reading it had become harder than running it. Somewhere along that road it was ported to Python. It was never made public – it was the private tooling behind a distribution, and nobody had requested access to it.

What brought it here is the build dashboard. ditana.org/builds makes a claim about every package Ditana ships, and a claim of that kind is worth exactly what its evidence is worth. The records that page reads are written by this pipeline, so the pipeline is part of the evidence.

It is not turnkey, and it is not meant to be. The hosts it publishes to, the paths on them and the key it signs with are properties of one installation; running it as it stands publishes nothing anywhere, and says so. What it is good for is reading: what a small distribution has to do in order to rebuild third-party recipes and still say something honest about the result, in the form that actually runs rather than in the form of an article about it.

## The invariant

The repository is published all-or-nothing. If one package cannot be built, or
its sources cannot be fetched, or the review gate finds something, nothing is
uploaded and nothing is released.

Ditana's claim is that its packages are always mutually consistent, so a
partially updated repository is worse than no update at all. `release_to_production()`
sits after the `try`/`except` in the pipeline, on a path no failure can reach.
That placement is the enforcement, not a comment.

The cost is real and is not hidden: measured against the last twelve months of
upstream history, the review gate stops a run roughly once every three and a
half days. That is the price of the guarantee, not a defect.

## Contents

| Path | Purpose |
|---|---|
| `bin/build-ditana-packages` | The pipeline: pull, review, decide, build, sign, upload, `repo-add` |
| `bin/signing-keys-test` | Controls for the upstream signing keys a package names: only keys currently held by the host are refreshed, and a source signed using any different key halts the run with the command that imports it |
| `bin/pre-build-hook-test` | Controls for the pre-build hook: it runs for a package of our own, and a hook in any other clone stops the run by name, regardless of whether that package is due to be rebuilt |
| `bin/package-settings-test` | Controls for `packages.d/`: the sudo rule compared with the call, what each build reads and under what condition a setting triggers a rebuild of its package (also for a PKGBUILD located in a subdirectory of its clone), a folder that no package directory matches, a folder containing something other than its `makepkg.conf` alone, a file named like a package directory, every package `packages.tsv` lists but the tree has no clone of, named in a stop that comes before its folder could be taken for a left-over one, every clone that `packages.tsv` has no line for or whose branch follows a remote that is not, by name and URL, one of its lines there, a package that moved to another group named once, under its new directory, and its clone, once renamed, going through the review gate, and how the setting for hardened_malloc affects `make` |
| `bin/publish-ditana-build` | Signs and publishes what a keyless build host produced, and releases it |
| `bin/pkgbuild-review-gate` | Classifies what each `git pull` brought in; stops the run for anything not safe by construction |
| `bin/pkgbuild-review-gate-test` | 46 test scenarios for the gate – 29 malicious attempts, 14 harmless modifications, and 3 lists of the files that reach makepkg, with the `install=` file named literally or through a variable – and controls for the commit it reviews a pull from: kept under the URL a clone pulls from, so that a renamed or fresh clone keeps it and one that comes to pull from elsewhere does not, a stop for a URL nothing has been accepted for yet, which says that the state file is missing only where it is, names what goes into the build to read, and says that the PKGBUILD may name an install file inside a package function, to be read as well, an error for a clone that pulls from no remote or a directory git cannot answer about, the conversion of a state file kept by directory, which a clone git cannot answer about leaves as it was, and that the documentation gives `--accept` with `--new` and says that the gate does not see an install file set inside a package function |
| `bin/makepkg-srcdest-preflight` | Detects cached VCS clones makepkg would refuse, before hours are spent |
| `bin/clone-preflight` | Detects package clones `git pull` would refuse, and names each one of them |
| `bin/clone-preflight-test` | Controls for that, checked against what git itself does |
| `bin/chrome-sandbox-check` | Finds packages whose sandbox helper for Chromium is not setuid root, which aborts on Ditana |
| `bin/chrome-sandbox-check-test` | Controls for that, against real package archives |
| `bin/soname-check` | Finds the libraries the packages of a release need and nothing would ship, and tells what releasing would break from what is broken already |
| `bin/soname-check-test` | Controls for that, against ELF files, packages and repositories it builds itself, and for what a stop, a notice and a check that cannot be carried out do to a run of the pipeline and its record, and for what a run that stops before the check says of the last one |
| `bin/setup-package-clones` | Creates the package clones with the correct remote layout |
| `bin/setup-package-clones-test` | Controls for that: each AUR package maintained here is assigned a push URL, and each directory listed in the manifest carries a build-order prefix |
| `bin/set-clone-mtimes` | Gives a fresh clone file times that reflect the age of its content |
| `bin/setup-buildroot` | Prepares a host for chroot builds: chroot, its pacman.conf, the sudo rules, and the directory via which a package’s own settings are accessed during its build |
| `bin/setup-buildroot-test` | Controls on how it rewrites `/etc/ditana/package-build.conf`: the servers and the build host are restored as bash read them from the old file, whether on a single line or spread across several, and a file that bash cannot read halts the process |
| `bin/export-signing-subkey` | Exports a signing subkey without its passphrase, for an unattended host |
| `bin/ditana-package-build` | Entry point of the unattended build; drops from root to the build user |
| `bin/ditana-test-install` | Installs the testing repository into a QEMU guest and records the verdict on the run |
| `bin/test-install-in-qemu` | The guest itself: config drive, unattended install, then boot what was installed and log in to it |
| `bin/test-install-in-qemu-test` | Controls for the banner probe and the login, against listeners that are not a guest, and concerning how the harness interprets what a guest reports |
| `bin/inspect-test-install` | Opens the disk a test installation wrote, and closes it again in the right order |
| `bin/release-after-test` | Releases a run to production once its test installation has passed |
| `bin/run-record-test` | Control for the run record: what goes into it, and that it reaches the servers |
| `bin/release-to-production-test` | Control for the release, against a local document root |
| `bin/ditana-test-install-test` | The reading of a medium, against media the test builds itself |
| `bin/systemd-units-test` | Whether the units name only executables the build host has |
| `bin/run-doctests` | The doctests the pipeline scripts carry beside the code they describe |
| `libexec/` | Steps that belong to a tool rather than to a person: releasing testing to production |
| `etc/` | The chroot's pacman.conf template, the sudoers rules `setup-buildroot` installs, and the answer file used by the nightly test installation |
| `packages.tsv` | Directory, remote name and fetch URL of every package clone |
| `packages.d/` | Settings a package holds for its own build, organized as a folder per package directory: a piece of makepkg.conf that its build in the chroot reads after the chroot’s own |
| `unshipped-libraries.tsv` | Libraries a package may need although nothing ships them, each with the reason |
| `systemd/` | Timer and service for the unattended build, plus the optional drop-in that puts it inside a maintenance lock |
| `docs/build-host.md` | How to stand a build host up from a fresh installation |
| `docs/testing-medium.md` | What the medium the nightly test installs from has to be, and how to build one |

## Before the first package is touched

The first check compares the package tree with `packages.tsv`. The loop builds and stages only the package directories it finds in the tree, so a package that `packages.tsv` lists but that has no clone there would be missing from the repository, and nothing would say so. Such a package stops the run, and every one of them is named, together with the three ways to settle it: `setup-package-clones` creates the clones that are missing, a package that moved to another group has its old clone renamed instead, and a package that is meant to leave the build is taken out of `packages.tsv`.

The second check compares them from the side of the tree. Every clone there needs its lines in `packages.tsv`, and the remote its checked-out branch follows, the one `git pull` fetches from, has to be one of them, by name and URL. `setup-package-clones` adds what is missing, a clone or a remote of one, but changes neither the fetch URL of a remote a clone already has nor the remote its branch follows, so a clone made after an older `packages.tsv` would otherwise go on pulling from wherever it always did, and the loop builds every clone it finds, listed or not; whether a package may run its pre-build hook, too, is decided by its lines in `packages.tsv`, not by what its clone pulls. Such a clone stops the run, and every one of them is named, with the remote it follows and the lines `packages.tsv` has for it. It is settled by hand: with `git remote set-url`, `git remote rename` or `git branch --set-upstream-to`, until its branch follows one of its lines, or, where the clone is the one that is right, by correcting its lines in `packages.tsv`; a clone without lines is given them, or taken out of the tree. Its other remotes do not matter, since the pipeline never fetches them. The URL that counts is the one git fetches from, so a `url.<base>.insteadOf` in git's configuration that rewrites it to another place counts as pulling from elsewhere as well. Such a clone is named with both URLs, the one its remote holds and the one git rewrites it to, and it is the rule that has to go: `git remote set-url` changes the URL the remote holds, not what the rule makes of it. Credentials a URL carries are left out of what the stop says, since that goes to the push service as it stands and into the public run record. A clone whose HEAD is detached, or whose branch follows no remote, is left to `clone-preflight`, which names it, and why `git pull` cannot update it.

A package that moves to another group keeps its clone: on every build host, the clone is renamed to the new directory, since beside a new one the old clone would stop the run, as one that `packages.tsv` has no line for. In this repository, the package's folder in `packages.d/`, if it has one, is renamed in the same commit as its lines in `packages.tsv`.

A package leaves the build once ditana-config no longer names it, with its clone taken out of the tree, its lines taken out of `packages.tsv`, and its folder taken out of `packages.d/` if it has one: taking out the clone alone stops the run, taking out the lines alone stops it at the clone left without them, and a folder left in `packages.d/` stops it as well. The folders in `packages.d/` are checked next; the section on a package's own build settings below says how.

Two preflights follow, and both exist for the same reason: a state that stops the run is worth far less as a finding observed hours in, after everything ahead of it has been built and uploaded. `makepkg-srcdest-preflight` compares the cached VCS clones against the URLs specified in the PKGBUILDs. `clone-preflight` fetches every package clone and inquires whether `git pull` can update it at all – an untracked file that an incoming commit would overwrite, a diverged branch, a detached HEAD, a remote that does not answer.

Both name every package they find rather than the first. The run stops at the first one anyway, so a second finding would otherwise wait a night for the first to be fixed, and a third for the second; the review gate learned that over fifteen nights in 2026, and the preflights are written so that it cannot repeat there.

Neither repairs anything. What stopped the run on 2026-09-17 was a detached signature this pipeline had produced in the clone and that upstream then committed: deleting it automatically would have been right in that case and wrong in general, because the same move hides a repository that ships such a file intentionally.

## The review gate

Ditana rebuilds third-party AUR PKGBUILDs into a repository its users trust
through pacman's `SigLevel`. The AUR has been under an active supply-chain
attack: orphaned packages were adopted and given malicious commits, which is
why adoption and pushes were disabled in August 2026. At least one packaged
PKGBUILD is orphaned — its `# Maintainer:` line is empty.

So every `git pull` is classified before anything is built. Version and release
bumps, comments, whitespace, `optdepends` text and checksums that accompany a
version change pass. A change to `source=`, to `url=`, to a VCS fragment, to
`install=`, to `provides=`/`conflicts=`/`replaces=`/`validpgpkeys=`, to any
function body, to the maintainer line, or a checksum that changes without a
version, stops the entire run.

The gate never sources the PKGBUILD — sourcing executes the top level of the
very file under suspicion. Everything is derived from a static, quote- and
here-document-aware scan, and it fails closed when the scan is unsure. The
comparison baseline is the last accepted commit, not the previous `HEAD`, so a
finding cannot be buried by a later harmless commit.

The last accepted commit is kept in `.pkgbuild-review-state.json`, beside the
package directories, under the URL of the remote the clone's checked-out
branch follows: the one `git pull` fetches from, as git's configuration
rewrites it, and the one the check before the first package compares with
`packages.tsv`. A clone that is renamed, or made afresh from that URL, keeps
it, and a clone that comes to pull from somewhere else has none. For a URL
without one the gate stops the run, rather than take what it finds as its
starting point. Either the package is new, or its clone pulls from another URL
than before: then everything that goes into its build is read. The stop names
the PKGBUILD, its local sources and the `install=` file set outside any
function, each with the command that shows it. The gate does not see an
install file set inside a package function, so the stop says that the
PKGBUILD may name one, to be read as well. What was read is accepted with
`pkgbuild-review-gate <clone> --new <commit> --accept`, naming the commit that
was read, as the stop does. Without `--new`, `--accept` records the commit
checked out when it is typed, and a run in between may have pulled past the
one that was read. Or the build host is new and lacks the file, which is then
copied from a build host that has it; the stop says the file is missing only
where it is. A file no gate keeping commits by URL has read yet keeps each
commit under the name of the package directory. The gate converts it the first
time it reads it: each entry goes to the URL its clone in the tree pulls from,
and an entry is dropped whose clone is not there, whose clone pulls from no
remote, or that disagrees with another entry about the commit for the same
URL, so that its package stops the run until it has been read again. The gate
says what it converted. Where git cannot answer about a clone at all, as for a
gate run by another user than the one owning the clones, it leaves the file as
it was and stops with an error that says so.

**What it does not do:** it reviews packaging metadata, not upstream source
code. For a `-git` package the upstream commit itself is unreviewed by design.

## The build runs in a chroot

Packages are built with `makechrootpkg` in `/var/lib/ditana-buildroot`, whose
own `pacman.conf` carries the Ditana repository. The host's `pacman.conf` is
never touched.

Pointing the host at the testing repository for the duration of a build is a
system-wide change with no reliable undo: `atexit` and `trap` survive an
exception but not an OOM kill, and a file left pointing at testing means the
next automatic system update pulls testing packages into the running system.

A package that has been built and signed is hardlinked into `<packages>/.repo`
and added to the database there. The chroot reaches that directory as a
`file://` repository — `arch-nspawn` bind-mounts every `file://` server it
finds in the chroot's `pacman.conf` by itself — which is how a package builds
against another Ditana package produced minutes earlier. The staging directory
is emptied at the start of every run, so a build can never succeed against a
version that is not going to be published.

The chroot verifies the signature of each of those packages rather than
trusting the local directory. It is the same check a user's pacman performs,
and it is the only point in the pipeline that would notice a package nobody can
install.

The chroot has a package cache of its own, `/var/cache/ditana-buildroot`, and
the host's is deliberately not listed beside it. pacman searches every cache
directory by file name, and a rebuild that keeps its version — a toolchain
rebuild does — produces a different file under the name it had before. Any
stale copy is then rejected against the new checksum and fails the whole
transaction.

`makechrootpkg` calls `makepkg` with `--skipinteg` and `--holdver` and neither
can be switched off from outside, so the pipeline fetches and verifies the
sources on the host first (`makepkg --verifysource`, or `makepkg -od
--noprepare` for VCS packages). Without that, no checksum and no source
signature would be verified anywhere, and the gate's rule that a checksum may
only change together with a version would be guarding nothing.

## The pre-build hook, for our own packages only

A package directory may carry an executable `pre-build-hook` beside its PKGBUILD. When the package is about to undergo rebuilding, the pipeline executes it within that directory before generating `.SRCINFO`, enabling it to stage what the PKGBUILD needs from elsewhere in the clone: the chroot accesses only the PKGBUILD’s directory and nothing located above it. ditana-assistant, whose PKGBUILD lives in `packaging/arch/`, uses this method to stage its sources from the repository’s root.

The hook runs on the build host, under the build user and outside the chroot, and the review gate does not look at it – a commit that adds one and bumps `pkgrel` passes. Thus, it runs exclusively for our own packages: those for which every remote in `packages.tsv` resides under `git@github.com:acrion/`. Any other clone – an AUR clone, or a clone of a fork of ours that keeps its AUR origin as a second remote – that carries a file of that name halts the run, irrespective of the file’s mode, and the package is named, alongside every other clone already in that state. This check occurs after every pull, regardless of whether the package is scheduled for rebuild, and the hook is neither executed nor passed over: executing it would hand the build host to anyone able to push to that remote, and passing over it would build a package whose PKGBUILD might depend on what the hook stages. A clone not listed in `packages.tsv` never gets that far: it halts the run before the first package, hook or no hook, as "Before the first package is touched" says.

Such a stop is settled by hand. Examine the hook, and then either move the package into a fork under `git@github.com:acrion/`, ensuring every remote of the clone and every line `packages.tsv` contains for it points there, or remove it from the build – its clone from the tree, its lines from `packages.tsv`, and its folder from `packages.d/` if it has one – once ditana-config no longer names it. Removing the hook within the clone is ineffective: that is a local change the pipeline did not make, and the next run will halt at it instead.

## A package's own build settings

Some packages need a build configuration setting that their recipe does not carry. hardened_malloc is the case that prompted this need: upstream builds use `-march=native` (`CONFIG_NATIVE := true` in `config/default.mk` and `config/light.mk`), meaning the library in the Ditana repository included AVX2 and BMI2 instructions specific to the build host and failed to execute on CPUs lacking those features. This option can only be disabled via a make variable, `CONFIG_NATIVE=false` on make's command line or within `MAKEFLAGS`; an environment variable does not override the assignment in the Makefile.

Such a configuration resides in this repository, at `packages.d/<directory>/makepkg.conf`, where the directory matches the name used in `packages.tsv`. It is a piece of `makepkg.conf`: `MAKEFLAGS+=...`, `CFLAGS`, `OPTIONS`, and exported variables. Not every setting that functions there functions within it. `PKGDEST`, `SRCDEST`, `BUILDDIR`, `LOGDEST`, and `SRCPKGDEST` override the layout that makechrootpkg establishes within the chroot, and `PKGEXT` overrides the extension the pipeline relies on when identifying what was built (`*.pkg.tar.zst`); furthermore, for a PKGBUILD with `options=(!makeflags)`, makepkg drops `MAKEFLAGS`, including any additions this file provides. makepkg consults the file during the build of that package inside the chroot, following the chroot's own `makepkg.conf` and after the components pacman places alongside it in `/etc/makepkg.conf.d/`, thus augmenting those settings and taking precedence when both set the same variable. For `001-hardened_malloc`, it holds `MAKEFLAGS+=" CONFIG_NATIVE=false"`. Only the build within the chroot reads it; the makepkg runs on the host that verify the sources and compute the version of a VCS package do not.

Nothing from it is included in the clone. An edit to the PKGBUILD there is a local change this pipeline did not make, and the next run stops at it; a file placed alongside the PKGBUILD is removed by `git clean` before the build. Nor does any item belonging to one package remain in the chroot's root, which every build is copied from. Before each build the pipeline writes the package's file, or a blank one, to `/var/lib/ditana-buildroot-package/makepkg.conf`, `makechrootpkg -D` binds it into the copy as `/etc/makepkg.conf.d/zz-ditana-package.conf`, and once the build concludes the pipeline empties it again. That path is identical for every package and on every host, so that the sudo rule can name it directly instead of accepting any argument in its place. `setup-buildroot` creates the directory.

The file is considered when determining whether to rebuild, just as the PKGBUILD is: a package is rebuilt if its artefacts are older than the file. Its modification time governs the decision, not the time of its commit. This repository is updated on the build host outside of the build process, and a setting committed before the package’s last build but pulled afterwards would otherwise never be incorporated into a build.

Of the file, only the modification time counts, not the content that was altered, and this applies in both directions. Removing a package's settings causes no rebuild: once the file is gone, the artefact constructed using those settings remains up to date. Conversely, any newer modification time triggers a rebuild, even if the content remains identical – after a fresh checkout of this repository, an edited comment, or a folder renamed due to its package being moved to another group. Every rebuild caused by `packages.d/` keeps the package's version, so the Ditana repository then holds a different build of the same version: whoever has the package installed does not receive it, and whoever still holds the old file in pacman's cache gets "invalid or corrupted package (checksum)" upon attempting to reinstall it. Therefore, changing or removing a setting affects users only with a new version of the package; for a package whose PKGBUILD we control, this means raising its `pkgrel`.

A folder within `packages.d/` that corresponds to no package directory in the tree stops the run before the first package is touched, and every such folder is named. The loop searches for a folder using the name of its package directory, so after a move to another group the old one would never be queried, and the setting would disappear without a word. The folder of a package that `packages.tsv` lists but that has no clone on this host yet is never taken for one of them: the missing clone stops the run before `packages.d/` is looked at, and renaming or removing the folder would lose the setting. A folder holding anything other than its `makepkg.conf`, or containing no `makepkg.conf` at all, also halts the run and is named in the same way: a typo like `makepkg.cnf` would otherwise be lost without a trace. A file directly located in `packages.d/`, such as a README, is ignored, unless its name begins with the prefix of a package directory (`001-` and similar). Such a file stops the run and is named as well: a setting written to `packages.d/001-foo` instead of `packages.d/001-foo/makepkg.conf` would otherwise vanish just as silently.

## What a built package is checked for

A package can compile successfully and still be one that does not work on Ditana. The case the pipeline identifies is Chromium’s sandbox helper. Ditana refuses user namespaces for programs that have not declared a need for one, so a program built using Chromium or Electron is left only with the setuid helper `chrome-sandbox` to build its sandbox, and without it the program aborts at start.

`chrome-sandbox-check` reads each package right after it is built, before it is signed, and stops the run for a helper that is not setuid root. The package is recorded as failed, with the path and the mode that were found. It covers the packages a run rebuilds; for the whole repository, run it over the archives there: `bin/chrome-sandbox-check <repository>/*.pkg.tar.zst`.

## The libraries a package needs

A package from the AUR is rebuilt here only when its PKGBUILD or its upstream moves. When Arch replaces a library with one of a new soname – libdisplay-info 0.4.0 brought `libdisplay-info.so.4` in place of `.so.3` on 2026-12-19 – or takes one out, as it took out `wlroots0.19`, a package built against the old one goes on needing it, and the first to notice used to be a user whose program no longer started.

So before every release, `soname-check` reads which libraries each ELF file in each package of the release needs (its `NEEDED` entries), and asks whether something still ships them where the loader looks for them: a package of the release itself, or of Arch's core, extra or multilib, with a file of that name directly in `/usr/lib` – in `/usr/lib32` for a 32-bit file – or in a directory of the file's `RUNPATH`, or of its `RPATH` if it has no `RUNPATH`, with `$ORIGIN` standing for the directory the file lies in. A file of that name anywhere else is no library the loader would load for it: Arch keeps an old `libicuuc.so.76` in directories of nsight-compute's and nsight-systems' own, and a program that needs it does not start on a system with ICU 78. Only ELF files for x86 are read: firmware for another processor is ELF as well, and needs nothing of this system. The check comes once every package of the run has been built and staged, rebuilt or not, since only then is it known what the run would release, and before the repository database reaches testing.

What nothing ships is judged against production, the repository users install from, reached as they reach it, through `/etc/pacman.d/ditana-mirrorlist`:

- A package that is new, or of which production holds another build, stops the run: releasing it would ship files that cannot load. Another build is told by the checksum of the archive, which the database of production keeps, and not by the version: the pipeline builds a package again under the version it has after a change in `packages.d/`, for a toolchain rebuild, or once its artefacts are deleted, and a build host seeded from another one holds the builds made there.
- So does a library that production ships today and the release would not, whichever package needs it: releasing would take it away from users who install the package that needs it afterwards, and, where the package that ships it stays in the build in a version without it, from those who have it installed already, with their next upgrade.
- A package that production holds exactly as it would be released, the same archive, and that lacks a library only because Arch no longer ships it, does not stop the run. Its files do not load on users' machines either way, so stopping would change nothing about it and hold back every other package. Every run reports it instead, naming the package, a file and the library, until it is settled – by a new version built against what Arch ships now, or by the package leaving the build: a run that comes to the check through `ditana-notify`, and a run that stops before it, at the review gate for one, in its own message, with what the last run that came to the check found and when that run started.

The message of a stop names the package, a file and the library of each finding, and what settles it; a notice that is due in the same night goes into that message rather than into a second one. The findings come first and the advice after them, since a push to the phone ends after 4095 bytes. Everything the check found, the stops, the notices and what it passed over, goes into the run record under `libraries`, and a check that could not be carried out, for whatever reason, is recorded there as `not-checked`.

A package may need a library on purpose that nothing ships. `unshipped-libraries.tsv` lists such a package and library, one line each, with the reason, and the check passes over them, whether the package is new, changed or neither. The package is named as pacman names it, since a package directory may build several. nvidia-580xx-utils is the first: NVIDIA ships its PKCS#11 module built against OpenSSL 1.1 beside the same module built against OpenSSL 3, and only the second finds its library on Arch. A line without a reason stops the run, and a line that matched nothing is named in the output of the run and in its record, so that one left over from a package that changed or left the build can be found.

The check fails closed. A package it cannot read, an ELF file in one whose headers point past its end, file lists it cannot fetch, a missing mirrorlist, an `unshipped-libraries.tsv` that is malformed or not UTF-8, or any other error that keeps it from looking stop the run: a release whose libraries nobody looked at is the one the check exists to prevent. It fetches the file lists of core, extra, multilib and production with every run, some 50 MB, using `pacman -Fy` under `fakeroot` into a directory of its own below `/var/tmp`, and `/etc/pacman.d/mirrorlist` for Arch's repositories. Run by hand, it takes package archives and says the same as in a run: `bin/soname-check <repository>/*.pkg.tar.zst`.

## Signing, and where the key lives

The machine that builds is the machine that compiles unreviewed upstream code.
It should not also be the machine that can vouch for the result.

Keeping the two apart is therefore an option and not a rule, and which one an installation takes is where its key lives. A build host without a key runs `build-ditana-packages --build-only`: it builds, and holds nothing that could vouch for the result. `publish-ditana-build`, on the machine where the key lives, fetches the artefacts, signs them, assembles the repository database and publishes. A build host that holds the signing subkey does that itself, and buys with it the one thing the split cannot have: a release gated on a test installation of exactly what was just built.

That protects the key, not the packages: the signing machine signs what the
build host produced, sight unseen. What it prevents is a build host that can
have arbitrary data signed at any time.

Packages are signed with a dedicated signing subkey rather than with the
primary key. A subkey can be revoked and replaced on its own — the primary key,
and therefore the fingerprint users trust, stays. It also cannot certify, so it
cannot mint further keys that existing keyrings would accept.

`SIGNING_KEY` in `bin/build-ditana-packages` ends in `!`, which means that key
and no other. Given a primary key or a user id, gpg signs with the newest
signing-capable subkey it can find, so a subkey created on a signing host would
silently take over — before the keyring carrying it has reached a single
installation, and every installation would then reject every package. The `!`
makes the changeover an edit rather than a side effect.

Rolling out a signing subkey is therefore ordered:

1. Create the subkey where the primary key lives.
2. Re-export the keyring package, bump it, and publish it — still signed with
   the previous key.
3. Wait until installations have picked the new keyring up.
4. `export-signing-subkey`, import the result on the signing host, and point
   `SIGNING_KEY` at the subkey.

Step 4 is a script rather than a command because the passphrase cannot be
removed after the fact on the target host: once only a subkey is imported,
`gpg --passwd` resolves to the primary key, finds a stub, and fails. It is
stripped where the primary key lives, in a throwaway keyring on `/dev/shm`, and
the script signs with the result before handing it over.

## Testing that the repository can be installed

A repository that builds, signs and uploads can still be one nobody can install from, and no amount of building catches that. So between the testing repository and the release there is one more step: the build host installs that very repository into a QEMU guest of its own, unattended, driven by an answer file on a small config drive – the same mechanism a hosting provider would use over PXE, which is why no keystrokes are simulated.

The guest must do two things. It must complete the installation, concluding with a reboot; and the installed system must start up autonomously, respond on port 22, and, once the harness has logged in, report nothing wrong with itself. The second is not a formality: an installation may write every file correctly and still result in a machine that fails to boot. Reaching the banner means the bootloader ran, the initramfs found and imported the ZFS pool, systemd reached multi-user, the network became active and a service started, and nothing is injected into the guest to arrange any of that.

The banner is sent before any login attempt, thus conveying no information about the rest of the system. The harness then logs in as `operator` using the test password, which is openly available, waits for the boot process to finish, and requires that all four desktops are installed, that no unit has failed, and that the journal from that boot holds no error beyond the noise generated by every virtual machine. This noise is represented as a brief list within the harness, with each item identifying its cause; currently, it holds the kernel’s alert about RETBleed. Any additional findings are included in the verdict’s detail, listing each error from the journal alongside the program and unit responsible for logging it. A login that is refused is retried repeatedly until the boot timeout expires, since until systemd-user-sessions has run, PAM refuses every login with the message indicating a wrong password. The password is passed to ssh via `SSH_ASKPASS`, eliminating the need for the build host to have `sshpass` or a key, and the guest’s host key is not stored: each installation uses fresh keys, and retaining the previous night’s key would cause ssh to refuse to send a password.

A second list within the harness holds known failures: errors that are real and are under correction elsewhere, yet their resolution has not yet arrived at what the nightly test installs. Such an error lets the run pass. Every run that advances to reading the journal names every entry from that list in its output, accompanied by the matching errors or the remark that none were found, and a run that no longer sees an entry once its fix is integrated is how one can tell that the entry may be removed.

A third outcome is neither of those two, and it used to appear as a hang. An answer file can request something this machine cannot be: a setting that is not available here, or one whose value is determined by another setting. The installer refuses such a file rather than installing a machine nobody requested, and it communicates this on the serial console, which is the sole channel a guest has while it is still running. The harness watches that console and ends the run in seconds with the installer’s own words, instead of enduring its timeout and reporting that the guest never reached its final reboot.

What the guest installs is the Quick profile, using ZFS; Quick automatically selects all four desktop environments. The server profile installs no desktop environment, leaving the desktop configuration in ditana-config untested, even though every push to its main branch immediately reaches `latest`. Quick alone would default to btrfs and leave the JDK out, while the server profile installs both. The answer file requests ZFS, ensuring that the DKMS build and ZFSBootMenu remain part of every night. It cannot request the JDK: in ditana-config, `install-java-jdk` follows the rule `NOT profile-quick`, which overrides any answer, and the installer refuses an answer file whose answer a rule has overridden. This installation therefore excludes the JDK, and no night tests it. The guest features a virtio GPU: with QEMU’s standard VGA, there is no render node, the installer finds no GPU suitable for a Wayland compositor, and niri is never installed.

The harness is a script of its own and is worth running by hand on any ISO, which is what Ditana does before a release. It touches no repository, no run record and no server.

    bin/test-install-in-qemu <iso> <answer-file.kdl> [work-dir]

The answer file resides within this repository at `etc/test-install.kdl`, and `ditana-test-install` relies on it unless an alternative is provided; any answer file used with the harness must establish that account with that password, and must install the four desktops. The harness needs `/dev/kvm`, `qemu-system-x86_64`, `qemu-img`, `mkfs.fat`, `mcopy`, `ssh`, and OVMF; `magick` turns the screenshot from a failed run into a PNG. `DITANA_TEST_INSTALL_TIMEOUT`, `_BOOT_TIMEOUT`, `_MEMORY`, `_DISK`, and `_SSH_PORT` are the adjustable parameters, and `_BOOT_TIMEOUT` covers the entire boot process until completion, not just until the banner appears.

Which repository the guest installs from is a property of the medium and not of the harness. An ISO built from a branch, or from main with `DITANA_BUILD_TESTING_ISO` set, installs from the testing repository; a release ISO installs from the production one. Testing both means building both and running the harness twice.

The harness records how far it got – `checking-medium`, `installing`, `installed`, `booted` – and `ditana-test-install` logs this in the run record, together with the guest’s screen state at the moment it gave up. Both elements are shown at [ditana.org/builds](https://ditana.org/builds/). A run that fails at `booted` indicates a startup occurred but was not clean, and its detail names the exact problem.

## Setting up a build host

Standing one up takes more than a checkout: a package tree seeded from a host that already has one, a chroot, a signing key, SSH access to the publish servers, and – for a host that tests what it built – an installation medium to test with. [`docs/build-host.md`](docs/build-host.md) is the
recipe, in the order it has to happen.

One thing there is worth knowing before it bites. The record of which upstream commit was last reviewed for each package lives beside the package tree and in no repository. A host set up without it stops at the first package and names every other one as waiting for the same decision, until the file is copied from a host that has it, or every package has been read and accepted by hand.

## It does not depend on a maintenance mechanism

A build must never overlap with a system update: pacman takes a database lock, and a package built halfway through an update of the toolchain it links against is not a package anyone should ship. Worse, an update that installs a kernel and reboots the machine takes a running test installation with it.

The unit shipped here works on any host; a drop-in next to it, installed only where it is wanted, puts the build inside such a lock. The pipeline itself never takes it and never calls the tool that provides it; notifications go the same way, through a single entry point when it exists and to standard output when it does not. On a host that does not update itself while a build could be running, the lock comes out of the unit and nothing else changes.

## Licence

AGPL-3.0-or-later. Every script carries the SPDX identifier; the full text is
in `LICENSE`.
