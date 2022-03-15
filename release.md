### Publishing a release

1. Ensure `doc/whats-new.md` is updated with the number of the version to be released.
2. Create a new tag and release with the `Create a new release` link on the home page.
3. Copy the section for this version from `doc/whats-new.md` into the release notes.
4. Publish the release!
5. Approve the automatic PR from conda-forge to release the new version on conda.
6. Make a new Zenodo entry for the new version on https://doi.org/10.5281/zenodo.6360326.
    1. Upload the `.tar.gz` from the GitHub release.
    2. Update the 'publication date'.
    3. Check for any new contributors since the previous release.
    4. Update the 'Version' tag.
    5. Update the link in 'Related/alternate identifiers' - the version number will need changing.
    6. Save and publish the release!