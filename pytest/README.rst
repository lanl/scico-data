pytest-split durations
======================

This directory used to contain test durations files for
`pytest-split <https://github.com/jerry-git/pytest-split>`_, which is used to
accelerate `pytest <https://github.com/pytest-dev/pytest>`_ runs in scico
project CI, for both Ubuntu and MacOS CI.

They have been removed from here. Neither file ever needed the LFS-backed
storage this repository provides: both are small (under 500KB
uncompressed), plain-text JSON files. The Ubuntu one now lives directly in
the `lanl/scico` repository, at
``.github/pytest-durations/ubuntu/.test_durations``, uncompressed; see that
repository's ``docs/source/contributing.rst`` for how to update it
(preferably via its ``update_pytest_durations.yml`` GitHub Actions
workflow, which opens a pull request with the result).

The MacOS durations file (``durations_macos.bz2``) was simply deleted, not
moved, since it was badly out of date and MacOS CI testing has since moved
to CircleCI (see `lanl/scico`'s ``.circleci/config.yml``), which runs the
full suite as a single, unsplit job rather than using `pytest-split` at
all (CircleCI's free/open-source plan limits MacOS to a single concurrent
job, so splitting would not help). If a MacOS durations database is ever
needed again, it should follow the same convention as the Ubuntu one above
(stored directly in `lanl/scico`, not here), not be re-added to this
directory.
