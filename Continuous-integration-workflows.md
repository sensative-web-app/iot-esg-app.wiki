## Gated commits
The repository on GitHub is set up for trunk-based development with gated commits, which means that changes are pushed to the default branch (which is `staging`) as soon as possible but (and this is the *gated* part) not before the automated tests pass for that commit. This ensures that commits on the default branch don't break the build.

In practical terms, this means that the `staging` branch is protected (with required checks configured on GitHub) and changes should instead be pushed to a temporary branch prefixed with `gate/`, e.g. `gate/this-stuff-works-for-sure`. If the automated tests complete successfully, the `staging` branch will be automatically updated to point to the tip of the temporary branch and the temporary branch will be deleted.

So, assuming you're working on the `staging` branch locally, where you would normally do this:
```
$ git push origin staging
```

you do this instead:
```
$ git push origin staging:gate/some-unique-name
```

Compared to other branch management strategies:
* It's similar to pushing directly to staging, except that it's asynchronous with a delay before the branch is actually updated. If there is a conflict (i.e. your local branch is not up-to-date with `staging`) the remedy is the same: You will have to fetch and merge or rebase. The difference is that you won't get the error message immediately when pushing but instead a little later when the CI job fails for the same reason.
* It's similar to creating a pull request, waiting for the checks to complete and then merging it, except that all these steps are performed automatically and it doesn't leave an empty and pointless PR behind as residue. In case of conflicts, there is no UI for merging and rebasing, so the equivalent steps will have to be performed locally.
