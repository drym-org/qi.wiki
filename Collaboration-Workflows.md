There are many things you could do to make collaboration with other developers more convenient. This page documents some options.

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
