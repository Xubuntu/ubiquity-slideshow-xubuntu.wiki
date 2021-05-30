# Ubiquity Slideshow Xubuntu Development

This repository is a bzr-to-git mirror from [lp:ubiquity-slideshow-ubuntu](https://code.launchpad.net/~ubiquity-slideshow/ubiquity-slideshow-ubuntu/html), forked for Xubuntu development and translations.

All changes have to be manually sent back to Launchpad with a bzr merge request.
* [Compare to upstream](https://github.com/Xubuntu/ubiquity-slideshow-xubuntu/compare/master...xubuntu#files_bucket)
* [Submit a merge request](https://code.launchpad.net/~ubiquity-slideshow/ubiquity-slideshow-ubuntu/html/+register-merge)

## Purpose

This branch exists to enable development and translations on the Xubuntu slideshow. Xubuntu-specific translations are synced to [Transifex](https://www.transifex.com/xubuntu/xubuntu-slideshow/). Once translated at 100%, the translations are committed back to the xubuntu branch.

## Implementation

* Bazaar branch [lp:ubiquity-slideshow-ubuntu](https://code.launchpad.net/~ubiquity-slideshow/ubiquity-slideshow-ubuntu/html) is mirrored using [git-remote-bzr](https://manpages.debian.org/stretch/git-remote-bzr/git-remote-bzr.1.en.html) to our master branch.
* `po/xubuntu/slideshow-xubuntu.pot` is translated on [Transifex](https://www.transifex.com/xubuntu/xubuntu-slideshow/) from our xubuntu branch.
* Our xubuntu branch is mirrored back to Launchpad at [lp:~xubuntu-doc/ubiquity-slideshow-ubuntu/xubuntu](https://code.launchpad.net/~xubuntu-doc/ubiquity-slideshow-ubuntu/xubuntu).

## Caveats

* Converting from bzr to git loses the common ancestor with lp:ubiquity-slideshow-ubuntu. This means the resulting branches can not be directly merged.
* The xubuntu branch requires manual merges from our auto-updating master branch.