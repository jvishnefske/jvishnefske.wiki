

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
4. Switch back to the release branch and ensure you are up to date by performing a fetch/pull.

```shell
git checkout release 
git fetch origin 
git pull origin release
```

5. Merge in the temporary branch you created in step 3.

```shell
git merge temp
```

6. Push the commit to Gerrit.

```shell
git push origin HEAD:refs/for/release
```

7. (Optional) Make any necessary amendments using the usual process. For example, you can amend the commit to change versions to "22.19.1-SNAPSHOT."

After completing step 7, your commit will be reflected on the Gerrit platform. You can find your commit [here](https://gerrit.cnhi.tech/c/pfd/+/83624).

8. Finally, delete the temporary branch.

```shell
git branch -D temp
```

By following these steps, you can effectively merge the dev branch of pfd into the release branch, overwriting the current branch to match the state of the dev branch.