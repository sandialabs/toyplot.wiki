* Verify `toyplot.__version__` is set to the correct new version number, using semantic versioning.
* Update `docs/release-notes.rst`.
* Update `docs/features.rst`.
* Run `docs/setup.py` to ensure all notebook-based content is up-to-date.
* Update the classifiers and description in `setup.py`.
* Commit the release changes.
* Tag the release commit.
* Add release notes in github.
* Build the new source release: `$ python setup.py sdist`
* Update the PyPI metadata using the newly-created PKG_INFO.
* Upload the new tar ball to PyPI.
* Bump `toyplot.__version__` to a new version number.