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