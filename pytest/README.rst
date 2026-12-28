pytest-split durations
======================

This directory contains test durations files for
`pytest-split <https://github.com/jerry-git/pytest-split>`_, which is used to
accelerate `pytest <https://github.com/pytest-dev/pytest>`_ runs in scico
project CI.

These files should be updated for both MacOS and Ubuntu test platforms whenever
significant changes are made to the scico test suite, and periodically even
without such changes, since the relative cost of individual tests drifts over
time as the test suite and its dependencies evolve; an out-of-date durations
file causes `pytest-split` to divide tests unevenly between CI jobs, so that
some finish much sooner than others.

Manual update
--------------

Updates can be computed manually, in a `scico` checkout with all test
dependencies installed, using::

    pytest --level=<n> --store-durations --durations-path <path-to-durations-file>

where `n` is 1 for MacOS and 2 for Ubuntu, and then bzipped before being used
to replace the corresponding existing file in this directory.

Updating the Ubuntu durations via GitHub Actions
--------------------------------------------------

Running the command above locally only produces durations representative of
the machine it runs on, which may differ substantially from the GitHub-hosted
`ubuntu-latest` runners used by CI. The `lanl/scico` repository has a
`workflow_dispatch`-only GitHub Actions workflow,
``update_pytest_durations.yml`` ("update pytest durations (ubuntu)"), that
runs the command above directly on an `ubuntu-latest` runner instead, so the
timings match the real CI environment. To use it:

1. In the `lanl/scico` repository's GitHub "Actions" tab, select "update
   pytest durations (ubuntu)" from the list of workflows, then "Run workflow"
   (on the `main` branch).
2. Once the run completes, download its ``durations_ubuntu`` artifact (from
   the run's page, or with ``gh run download <run-id> -n durations_ubuntu``).
   This gives a ready-to-use ``durations_ubuntu.bz2`` file.
3. The workflow cannot commit this file directly: it lives here, in
   `lanl/scico-data`, a different repository from the one the workflow runs
   in, which it has no write access to by default. In a checkout of this
   repository, replace ``pytest/durations_ubuntu.bz2`` with the downloaded
   file, then commit and push (on a branch, with a PR, if this repository
   requires that).
4. Back in a `lanl/scico` checkout, update the `data` submodule pointer to
   the new `lanl/scico-data` commit (e.g. ``git submodule update --remote
   data``) and open a PR there for the pointer bump.

There is currently no equivalent automated workflow for the MacOS durations
file, since MacOS CI testing runs on CircleCI (not GitHub Actions, due to
persistent GitHub-hosted MacOS runner capacity shortfalls), and CircleCI's
free/open-source plan limits MacOS to a single concurrent job, so a
dedicated durations-only job there would compete with, rather than run
alongside, regular MacOS test runs. For now, updating
``durations_macos.bz2`` still requires the fully manual process described
above, ideally run on hardware similar to CircleCI's MacOS executors.
