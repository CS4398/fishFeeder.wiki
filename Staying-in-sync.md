### Keep up with the cool kids

Before you start developing or adding changes make sure you have the latest code.
 1. Checkout the master branch (from command line)
      ```
      git checkout master
      ```
 2. Fetch and merge the changes from the `upstream` master. This will `fetch` all the latest changes from the team and `merge` them onto your local master branch.

      ```
      git fetch upstream master
      git merge upstream/master
      ```

    Resolve merge conflicts if necessary.

 3. Push to **YOUR** remote master. This will keep your remote master branch caught up with the team's master branch.

     ```
     git push origin master
     ```

     Verify that your remote is up-to-date. You should see `This branch is even with CS4398:master` on your github forked repo.



### Ch-Ch-Changes

***NEVER DEVELOP ON THE MASTER BRANCH***

With that in mind let's prepare to make some changes!
 1. **STOP!** Do everything listed above
 2. Create and checkout a new branch (use whatever name you want)
     
      ```
      git checkout -b new_branch_name
      ```

 3. Make your changes! Yay!
 4. View the current status at any time by running this command:

      ```
      git status
      ```
    
 5. Stage your changes:

      ```
      git add .
      ```

 6. View the current status of your local git repo again to make sure anything that was red is now green

      ```
      git status
      ```
    
 7. Commit the changes to your local branch:

      ```
      git commit -m 'describe your changes'
      ```
    
 8. Push changes to your remote repo:

      ```
      git push origin new_branch_name
      ```

[<< Getting Setup](https://github.com/CS4398/fishFeeder/wiki/Getting-Setup) | [Create a PR >> ](https://github.com/CS4398/fishFeeder/wiki/Create-a-PR)
    


