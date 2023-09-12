Build command:

    gbp buildpackage --git-ignore-new
    gbp buildpackage --git-ignore-new -S

Clean command:

    make -f debian/rules clean

New upstream release (not tested yet):

    git fetch origin
    git checkout debian
    git merge 2.0.3
    gbp dch --release --auto -D unstable -N 2.0.3-1  # fix email address
    git commit -m "Release 2.0.3" debian/changelog
    # clean command
    gbp buildpackage
    gbp buildpackage -S