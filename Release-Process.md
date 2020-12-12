This documents all steps of the release process for asciidoc-py3.

1. Make sure [CHANGELOG.txt](https://github.com/asciidoc/asciidoc-py3/blob/master/CHANGELOG.txt) is up-to-date
1. update [configure.ac](https://github.com/asciidoc/asciidoc-py3/blob/master/configure.ac) to have right version + date
1. After regenerating the makefile (`autoconf; ./configure`), run `make vers_update` and commit changed python files
1. Create release on GitHub under https://github.com/asciidoc/asciidoc-py3/releases, this will automatically:
    1. Generate a .tar.gz and zip files and attach it to the posted release
    1. Update the [homebrew formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/asciidoc.rb)

For new major versions, optionally post on https://groups.google.com/forum/#!forum/asciidoc.