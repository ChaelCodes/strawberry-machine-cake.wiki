## Creating a new Branch
### Why?
New branches store code until you're ready to deploy it. We can review it prior to shipping, and code climate and semaphore can run on the code that'll soon be applied to master. If a branch isn't working out, we can discard all changes without any risk to the master branch.
### How?
1. Move to your master branch. The master branch is the current production version of the application.
```
git checkout master
```
2. Get any recent changes to master.
```
git pull
```
Troubleshooting: If you encounter a merge issue, `git reset --hard origin/master`. This will wipe out all of your changes on the master branch and replace them with the current master branch. Since you shouldn't have any changes on master, removing all of these is fine.
3. Create your new branch
```
git checkout -b <initials>/<branch-name>
```
4. Apply any changes from the master branch to your branch
```
bundle # this adds any new gems
rake db:migrate # this applies any pending migrations to your database.
```
5. Validate that you're not bringing along extra changes. Sometimes, when you run `rake db:migrate`, the resulting db schema will not perfectly match master. In order to have clean branches and to avoid constantly swapping the format of db/schema.rb back and forth, we'll exclude those changes.
```
git status # allows you to see any changes that have occurred
git stash # stores those changes away (never to be seen again)
```
## Rebasing an existing Branch
### Why?
One of the benefits of not working on the master branch is that multiple people can develop at the same time. On their own branches, which may get merged before yours completes. Rebasing pulls in their changes and layers yours on top of theirs. Ensuring that your changes will still work in the new version of the app is incredibly important.
### How?
1. Fetch all new changes. This will issue a request to git to find all the new changes, but does not apply them.
```
git fetch
```
2. Rebase! This will apply all changes from the master branch, and then start applying your commits one by one.
```
git rebase origin/master
```
3. If you encounter Merge conflicts while rebasing, that means that you and the code you're merging in have modified the same lines of code. Manually modify the files that have conflicts and add them.
```
git add # add files after you've fixed the merge conflicts
git rebase --continue # continue the rebase
```
4. Handle any changes that need to be made locally.
```
bundle # installs any new gems
rake db:migrate # updates local database
```