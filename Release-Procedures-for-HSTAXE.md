# Release Procedures for the hstaxe Package

Releases for this package are expected to be very infrequent, for bug fixes only. Therefore, these directions are specific to working with the main repository itself. The workflow could alternately include working from your own fork of the repository to prepare the release.

You should have the repository checked out locally:

    $ git remote -v
    origin	https://github.com/spacetelescope/hstaxe (fetch)
    origin	https://github.com/spacetelescope/hstaxe (push)


## Prepare the master branch for release
These steps should be undertaken on the master branch:

1. Update CHANGES.rst to have the correct release version and date. Change "unreleased" next to the intended release to the current date in YYYY-MM-DD format.

2. Update README.md to show the latest release version in the "Software vs DMS build version map" and be sure to update the date and CRDS_CONTEXT this release is being currently tested with.

3. merge it to origin (or create a PR to origin if you are working from a fork)


## Prepare the release branch
If you're making a major or minor version release, then the release branch will not yet exist.

Update pointer to master:

    $ git fetch origin
    $ git checkout master
    $ git pull origin master


Verify that the last commit in the log is as expected:

    $ git log


Create a new release branch. The name of the release branch should share the major and minor version of your release versionFor example, when releasing 0.7.0, name the branch 0.7.x.

    $ git checkout -b a.b.x origin/master

Push the branch to the remote.

    $ git push -u origin HEAD


## Create the release tag locally

At this point, you should have the release branch checked out and ready to tag.

Create an annotated tag with a name that matches your intended release and a useful message:

    $ git tag -a a.b.c -m "HSTAXE release a.b.c"

## Test your package against the pypi test server

Before proceeding, you will need to `pip install twine pep517`. You will also need to make sure that you have an account on test as well as pypi to do the release afterwards, as well as maintainer rights.

Checkout the release tag, clean the directory, and make sure umask and permissions are set correctly:

    $ git checkout a.b.c
    $ git clean -xdf
    $ umask 0022
    $ chmod -R a+Xr .


Check the package setup and create the package sdist and wheel:

    $ python -m pep517.check .
    $ python -m pep517.build .

Upload the package to PyPi's test server:

    $ twine check --strict dist/*
    $ twine upload --repository testpypi dist/*


Make sure that everything uploaded to the test server, create a new local environment, and run local tests to make sure everything is good.

## Make the release official on pypi and github

If publishing to the PyPi test server above worked well, push the new tag to the upstream remote on Github:

    $ git push upstream a.b.c

Go to https://github.com/spacetelescope/hstaxe/releases and draft a new release with the existing a.b.c tag used above. Make sure the changelog and release notes are what you expect

    $ twine upload dist/*

## Maintain the stable branch

The stable branch points to the latest official release of hstaxe. If the current release has become the latest, then the next step is to rewrite the stable branch to point our new tag.

    $ git checkout stable
    $ git reset --hard a.b.c
    $ git push origin stable --force


## Prepare the update for Astroconda

Make sure you have forked a copy of the repo: https://github.com/astroconda/astroconda-contrib

Find the hstaxe directory, update the version and requirements information in the meta.yaml file, make a PR to have it verified for merging.


## Prepare the master branch for further development

Add a new section for future development into the CHANGES.rst file

Tag the HEAD of the master branch with a development tag. This allows the setuptools-scm plugin to identify code installed as the latest version.

    $ git add CHANGES.rst
    $ git commit -m "Updating changes for future development"
    $ git fetch origin
    $ git checkout origin/master
    $ git push origin/master

## Update the Artifactory regression data
If the release results in a change to the test data (notebooks, inputs, outputs), then make sure that the tests have all been run locally and update the files on Artifactory for reference.


