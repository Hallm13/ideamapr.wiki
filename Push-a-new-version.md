At the terminal, first go to the folder where the code is (using `cd`), and then type in:

* `git fetch origin`
* `git merge origin`

Unless there are errors in the previous step, the following should then immediately deploy the code to Heroku:

* `git push heroku`

Note: if you are not logged in to Heroku, the above might throw an error, in which case login by typing in:

* `heroku login`

## Looking at existing Heroku remotes

If you type in `git config -l`, it lists all the remote code locations, including the ones at Heroku. 
