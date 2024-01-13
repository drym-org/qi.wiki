When [[making a new release]], we may be freshly (at least transitively, via a dependency) relying on libraries or APIs that were added in a recent version of Racket. In this case, we want to make sure that older versions of Racket use a version of your repo prior to the changes you are about to make. The standard way to do this in Racket is adding [version exceptions](https://docs.racket-lang.org/pkg/getting-started.html#%28part._.Version_.Exceptions%29).

**Note: This should ideally be done before merging the fresh changes!**

To do this for Qi:

1. First, create a new "maintenance" branch from your existing main branch. For example:

```
$ git checkout main
$ git checkout -b v3.0-maintenance
$ git push upstream
```

2. Sign in to the [Racket Package Server](https://pkgd.racket-lang.org/pkgn/)
3. Search for "qi" (or click into the upper right dropdown and "My packages")
4. Open each Qi package (the detail view) in a new tab. Follow the remaining instructions for each of them, one at a time.
5. Click "Edit this package"
6. Scroll down to "Package Versions & Sources"
7. Scroll all the way to the bottom of that section to the button "Add Racket version that will have a different source"

<img width="441" alt="Screen Shot 2024-01-13 at 12 00 57 PM" src="https://github.com/drym-org/qi/assets/401668/199df70a-f108-4fdb-8942-d1b87bfaa1d1">

8. Write the Racket version in the field (e.g. "8.3") and click that button
9. It will now add the fields for the new version to the matrix. Populate these fields with the new branch you created, keeping all of the other fields the same as for the other version exceptions.

<img width="1151" alt="Screen Shot 2024-01-13 at 12 09 52 PM" src="https://github.com/drym-org/qi/assets/401668/27f44694-2b1a-4e1b-bf77-a5cd13c9c593">

10. Do this for all of the Qi packages
11. If this is being done _after merging your changes_ (ideally not), then click the account dropdown at the top right and "Rescan all of my packages."
