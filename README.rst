scico-data
==========

Data for the `SCICO <https://github.com/lanl/scico>`_ project.


Git LFS storage on GitLab
--------------------------

This repository uses `Git LFS <https://git-lfs.com/>`__ for large
binary files (e.g. the ``foam_3d*`` arrays under ``examples``). The
LFS objects themselves are hosted on GitLab rather than GitHub (see
``.lfsconfig``), since GitHub's free LFS storage quota was exhausted;
the git repository itself (commits, trees, pointer files) remains on
GitHub as before.

A consequence of this split is that **every** ``git push`` to this
repository contacts GitLab, even one that does not touch any
LFS-tracked file. Git LFS installs a ``pre-push`` hook that always
runs on push; as part of that hook, if ``lfs.<url>.locksverify`` is
not set, Git LFS probes the LFS server to auto-detect support for file
locking, and this probe requires authenticating against GitLab. This
is expected behaviour of Git LFS, not specific to this repository, and
it cannot be turned off via a setting committed to this repository:
Git LFS treats ``locksverify`` (along with a few other
security-relevant keys) as unsafe to read from the tracked
``.lfsconfig`` file, since anyone able to open a PR could otherwise
disable it for every other contributor's clone. It must instead be
set locally by each contributor. Combined with setting up a GitLab
credential helper so that the (still required) authentication does
not prompt interactively on every push, this removes most of the
friction.

**1. Disable the local-locking auto-probe** (run once per clone)::

    git config lfs.https://gitlab.com/scicomim/scico-data.git/info/lfs.locksverify false

**2. Set up a GitLab credential helper**, so that authentication
against GitLab is cached instead of prompting on every push. GitLab
requires a `personal access token
<https://gitlab.com/-/user_settings/personal_access_tokens>`__ with
at least the ``write_repository`` scope in place of a password for
HTTPS git/LFS operations.

*macOS*: use the Keychain-backed helper that ships with Git::

    git config --global credential.https://gitlab.com.helper osxkeychain

The next push or pull that needs GitLab authentication will prompt
once for a username and the personal access token (used as the
password); it is then stored in the macOS Keychain and reused
automatically.

*Linux*: Git does not bundle a secure credential helper by default,
so install one separately. If a desktop keyring (GNOME Keyring or
KWallet) is available, prefer ``libsecret``, which stores the token
encrypted in that keyring::

    sudo apt install libsecret-1-0 libsecret-1-dev  # or equivalent for your distro
    sudo make --directory /usr/share/doc/git/contrib/credential/libsecret
    git config --global credential.https://gitlab.com.helper \
        /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret

If no keyring is available (e.g. a headless machine), two less secure
fallbacks are::

    # Cache in memory only, for a limited time (default 15 minutes)
    git config --global credential.https://gitlab.com.helper 'cache --timeout=3600'

    # Persist indefinitely in plain text in ~/.git-credentials
    git config --global credential.https://gitlab.com.helper store

With a credential helper configured, any authentication that Git LFS
still needs (e.g. uploading new LFS objects after a change to one of
the large binary files) happens without further prompting.
