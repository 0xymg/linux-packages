# Linux packages for NotepadRR

[NotepadRR](https://github.com/0xymg/notepadrr) is a text and source code editor with the tabs, menus and tools of Notepad++. This repository offers it to `apt`, `dnf` and `zypper`, on x86_64 and arm64 systems with glibc 2.35 or later.

## Debian and Ubuntu

```sh
sudo curl -fsSLo /etc/apt/sources.list.d/notepadrr.sources https://0xymg.github.io/linux-packages/notepadrr.sources
sudo apt update
sudo apt install notepadrr
```

## Fedora

```sh
sudo curl -fsSLo /etc/yum.repos.d/notepadrr.repo https://0xymg.github.io/linux-packages/notepadrr.repo
sudo dnf install notepadrr
```

`dnf` looks at a repository again after two days. `sudo dnf upgrade --refresh` looks at once.

## openSUSE

```sh
sudo zypper addrepo https://0xymg.github.io/linux-packages/notepadrr.repo
sudo zypper install notepadrr
```

If you added the repository before 1.0.0-rc.4, run `sudo zypper modifyrepo --refresh notepadrr` once. zypper then looks for new versions by itself.

New versions come with the updates of your system.

## Signing key

`dnf` and `zypper` ask once whether to trust the key that signs the packages. It has this fingerprint:

```
3843 93A7 1EFE 4FCA 76EB  FC4E B239 925E 78D8 A54B
```
