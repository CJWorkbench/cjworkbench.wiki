## Working on new features

1. To start working on a new feature (ideally one that's captured as a user story in Pivotal), create a new branch:

`git checkout -b name-of-feature`
(or the equivalent in your IDE)

2. Make changes and commit as you go. It's a good idea to group commits into logical chunks, especially if your change touches multiple areas of the code. If you wait until your work is finished to commit your work, break it up into smaller commits so it's easier to see what you did in the commit history.

One good way to do this is to use the interactive commit menu: `git commit -i`, or the version control feature of your IDE.

3. Run tests
```
./manage.py test
npm test
```

4. Push your branch to remote: `git push origin name-of-feature`

5. Open a [Pull Request](https://help.github.com/articles/about-pull-requests/) on Github and request a code review from another team member in the Workbench Slack channel.

6. Your reviewer will either request additional changes (go back to step 2 and repeat!) or merge your changes and delete your topic branch from remote.

7. Delete your topic branch from your local copy: `git branch -D name-of-feature`


## If you just need to make a small change

1. Checkout out the master branch on your local machine and pull in the latest changes:
```
git checkout master
git pull --rebase origin master
```

2. Make sure tests pass. This is a great moment to write your tests if you haven't already. All code, front and back end, needs unit tests.
```
python manage.py test
npm test
```

3. Check what you've changed. Use the GUI in your editor (VS Studio, PyCharm) or do

`git diff`

If you discover you've edited some file and you want to undo all your changes on that file (*warning will destroy all your edits*), you can undo all of your edits with

`git checkout [filename]`

4. If it all looks good, commit. Again you can use your GUI, or to commit all changed files do

`git commit -am "My changes"`

5. Push to the server

`git push`

5. At this point you may discover that other people have pushed before you. If others have commits on master ahead of you, do

`git pull --rebase origin master`

6. There may be conflicts. If so, edit each file with conflicts, then do

`git add [conflicted file]`

to tell git you are done fixing that file. When done fixing and adding all merge conflicts:

`git rebase --continue`

And finally:

`git push origin master`