### 0. Set up your *nix environment.

* [Windows with Cygwin](Cygwin-Setup)
* Ubuntu Linux: `apt-get love install build-essential unzip git imagemagick wget zip tar`

### 1. Clone the repo (in either Cygwin or *nix/Linux):

```bash
$ git clone https://github.com/josefnpat/roguecraft-squadron.git
Cloning into 'roguecraft-squadron'...
remote: Counting objects: 2566, done.
remote: Compressing objects: 100% (322/322), done.
remote: Total 2566 (delta 205), reused 0 (delta 0), pack-reused 2244
Receiving objects: 100% (2566/2566), 112.19 MiB | 2.62 MiB/s, done.
Resolving deltas: 100% (1677/1677), done.
Checking connectivity... done.

$ cd roguecraft-squadron
```

### 2. Build the LÖVE dependencies:

```bash
$ make deps
[ ... snip ... ]
```
! Use _make love_ if this step does not apply.

### 3. Run RCS:

```bash
$ make run loveargs="nocheck"
```