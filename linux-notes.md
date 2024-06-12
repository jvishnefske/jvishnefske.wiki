

to set kernel menu

    grub2-set-default [number]
    grubby --default-kernel

## Branch merge, Jenkins style

Merging one branch into another and effectively overwriting the current branch to update it to the state of the new branch can be done using the Jenkins style merge. This method is similar to the "-s ours" strategy in git merge. The goal is to merge the dev branch of pfd into the release branch without having to resolve conflicts and maintain a normal-looking history.

To achieve this, follow the steps outlined below:

1. Check out the SHA of the point on the dev branch that you want to merge into the release branch. For example, tag 22.19.0.

```shell
git checkout 22.19.0
```

2. Merge in the release branch using the ours strategy to ignore any changes on the release branch.

```shell
git merge -s ours origin/release
```

3. Create a temporary branch to hold the changes.

```shell
git checkout -b temp
```

4. Switch back to the release branch and ensure you are up