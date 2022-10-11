This covers the process of making a new release.

First, run some checks locally (though it's not really necessary since CI will do these anyway).

# Build package, docs, and check dependencies

```
  make build-all
```

# Check dependencies

```
  make check-deps
```

# Cutting a New Release

Bump the version in `info.rkt` and make a fresh commit

```
  (define version "i.j.k") ; numbers corresponding to major.minor.patch
```

Tag the release commit

```
  git tag -n<NUM>  # list existing tags and annotations; if specified, NUM configures verbosity
  git tag -a <new version number> -m "<release message>"  # or leave out -m to enter it in Vim
```

Push the changes including the new tag to origin

```
  git push --follow-tags  # push new tag to remote
```
