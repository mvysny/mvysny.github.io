---
layout: post
title: Bye bye Ubuntu, hello Fedora
date: 2026-12-08 10:32:34 +0200
---

Ever since I [came back to Linux](../back-to-linux/), my desktop has been Ubuntu.
Lately I've been running Fedora 45 next to Ubuntu 26.10 and comparing the two.
I'm not done evaluating yet, but I'm quite close to jumping the gun. Here's why,
and what's still holding me back.

# The vanilla feel

Fedora feels vanilla. GNOME is GNOME the way the GNOME folks made it, and most
everything else is just as upstream ships it.

Ubuntu, on the other hand, keeps sneaking in something custom from Canonical:
snap instead of Flatpak, netplan in front of NetworkManager, Ubuntu Dock and
Enhanced Tiling bolted onto GNOME. Any one of those alone would be fine. All of
them together give me slight 'embrace, extend, extinguish' vibes: take the
upstream thing, put a Canonical layer on top, and over time the Canonical layer
becomes the thing you depend on.

# Newer everything

Fedora moves to newer kernels during a release's lifetime, while Ubuntu mostly
stays on the kernel it shipped with. The same goes for packages in general:

- lazygit 0.66.3 on Fedora vs 0.57 on Ubuntu
- Ruby 4 on Fedora vs Ruby 3 on Ubuntu

And on Fedora, `gem install` just works: as a regular user it installs into my
home, with no need to fiddle with the local gem path like I did in my
[Ruby post](../ruby/).

# Anaconda

I love [Anaconda](https://github.com/rhinstaller/anaconda), Fedora's installer.
Tick "Encrypt my data", and the default disk setup is exactly what I want: btrfs
on LUKS2. No custom partitioning, no fiddling.

The Ubuntu Desktop installer can't do this, so on Ubuntu I had to
[install Ubuntu Server first and add the desktop afterwards](../ubuntu-desktop-from-server/),
then clean up after it.

# Already ported

I've ported my two Ubuntu setup projects to Fedora:

- [fedora-systemd-boot-mok-shim](https://github.com/mvysny/fedora-systemd-boot-mok-shim),
  the port of [ubuntu-systemd-boot-mok-shim](https://github.com/mvysny/ubuntu-systemd-boot-mok-shim).
  It replaces GRUB with a signed shim → systemd-boot → UKI chain, which closes
  the unsigned-initrd hole that GRUB leaves open to an evil maid. Fedora already
  drives the upstream pipeline itself (`kernel-install`, ukify, dracut), so the
  script only adds what Fedora doesn't ship: the MOK, a signed systemd-boot, and
  a firmware to-do list. Vanilla pays off here, too.
- [lazyvim-fedora](https://github.com/mvysny/lazyvim-fedora), the port of
  [lazyvim-ubuntu](https://github.com/mvysny/lazyvim-ubuntu). It sets up
  [LazyVim](../lazyvim-for-idea-devs/), Alacritty and Ruby, all from dnf,
  including that fresh lazygit.

# What I'll miss

A bit of an irony: the Canonical invention that makes leaving hard is snap.
Not that I'll miss snap itself, but I'll miss four apps I got through it:
`intellij-idea`, `android-studio`, `pinta` and `steam`. I'll need to find
replacements for those four.

NVIDIA proprietary drivers are slightly tricky. On Ubuntu, they come prebuilt
and signed by Canonical: `ubuntu-drivers install` and done, Secure Boot
included. Fedora doesn't ship them at all; they come from RPM Fusion, the kernel
module gets built on my machine after every kernel update, and with Secure Boot
on it has to be signed with a key I enroll myself. I'm on familiar terms with
MOK enrollment by now, so I'm not scared, but I'll need to figure it out. Newer
kernels cut both ways here, too: a fresh kernel can land before NVIDIA's driver
is ready for it.

I also slightly dislike that LibreOffice pulls in Java, a runtime I never asked
for. But that's acceptable.

# What I won't miss

Ubuntu Dock and Enhanced Tiling. Plain GNOME it is.

# Verdict

Still evaluating, but I'm quite close to jumping the gun. I'll keep you posted.
