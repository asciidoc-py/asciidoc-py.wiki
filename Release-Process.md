This documents all steps of the release process for asciidoc-py3.

1. Make sure [CHANGELOG.txt](https://github.com/asciidoc/asciidoc-py3/blob/master/CHANGELOG.txt) is up-to-date
1. update [configure.ac](https://github.com/asciidoc/asciidoc-py3/blob/master/configure.ac) to have right version + date
1. After regenerating the makefile (`autoconf; ./configure`), run `make vers_update` and commit changed python files
1. Create release on GitHub under https://github.com/asciidoc/asciidoc-py3/releases (this will automatically kick off a [GitHub action](https://github.com/asciidoc/asciidoc-py3/blob/master/.github/workflows/release.yml) that generates a tar.gz and zip file and attach it to the release)
1. Create PR on homebrew updating [asciidoc formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/asciidoc.rb)
1. Update configure.ac and set version to next minor bugfix release with `-SNAPSHOT` (e.g. if releasing `9.0.0`, then `9.0.1-SNAPSHOT`)

For new major versions, optionally post on https://groups.google.com/forum/#!forum/asciidoc.