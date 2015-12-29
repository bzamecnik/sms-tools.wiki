Versioning scheme is [SemVer](http://semver.org/) (Semantic Versioning).

- make sure tests are ok
- update the `CHANGELOG.md`
- update version in `__init__.py`
- commit these things
- git tag with the current version
- push the commits + tags
- `rm dist/*`
- `python setup.py sdist`
- `python setup.py bdist_wheel`
- `twine upload dist/*`

This needs PyPI credentials set up.