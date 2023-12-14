There are many things you could do to make collaboration with other developers more convenient. This page documents some options and conventions.

### Merging and Rebasing

Generally speaking, we _rebase away_ from main, and _merge towards_ main. For instance, feature branches (especially big ones) are typically _rebased_ onto main to get the latest changes on main prior to _merging_ them. This ensures that:

1. The feature branch will represent the proposed state of the main branch and any would-be issues would be noticed prior to the merge.
2. It avoids gratuitous complexity in the commit history (three-way merges, etc.) by ensuring that merging only happens in one direction (i.e. towards main).

### Git Remotes For Each Collaborator

In your local repo,
```
$ git remote add <them> git@github.com:<their_username>/qi.git
```

... where "them" is any convenient alias you'd like to use to refer to your new friend, the other developer.

Now you can always:

```
$ git fetch <them>
```

to try out their latest changes. If you want to make local changes or contribute to their branch, you could use:

```
$ git checkout -b <them>-<branch_name> <them>/<branch_name>
```
