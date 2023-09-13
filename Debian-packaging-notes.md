Build command:

    gbp buildpackage --git-ignore-new
    gbp buildpackage --git-ignore-new -S

Clean command:

    make -f debian/rules clean

New upstream release:

    # make sure upstream release is tagged
    git fetch origin
    git checkout debian
    git merge pip
    version="$(git describe --tags $(git rev-list --tags --max-count=1))"
    gbp dch --release --auto -D unstable -N "${version}-1"  # fix email address
    git commit -m "debian: Release ${version}" debian/changelog
    git push origin debian

    git checkout debian-old
    git merge pip
    git merge debian  # Keep setup.py, do not delete it
    # revert commits from debian that are only for newer systems
    # edit and commit changelog if needed
    git push origin debian-old

New debian patch release:

    git checkout debian
    # do the changes, commit them
    version="2.1.3-2"
    gbp dch --release --auto -D unstable -N "${version}"  # fix email address
    git commit -m "debian: ${version}" debian/changelog
    git push origin debian

    git checkout debian-old
    git merge debian  # Keep setup.py, do not delete it
    # revert commits from debian that are only for newer systems
    # edit changelog if needed
    git commit -m "debian: ${version} for older debians" debian/changelog
    git push origin debian-old