At the terminal, first go to the folder where the code is (using `cd`), and then type in:

* `git fetch origin`
* `git merge origin`

Unless there are errors in the previous step, the following should then immediately deploy the code to Heroku:

* `git push heroku`

Note: if you are not logged in to Heroku, the above might throw an error, in which case login by typing in:

* `heroku login`

## Looking at existing Heroku remotes

If you type in `git config -l`, it lists all the remote code locations, including the ones at Heroku. 

## Pushing to a new app

Assume you have created the app on Heroku (with the required resources and config variables set) and its name is `ideamapr-newcity` (because Heroku requires your app names to be unique.)

Then you would type in the following:

* `git remote add ideamapr-newcity https://git.heroku.com/ideamapr-newcity.git`
* `git push ideamapr-newcity`

If you have been notified that this new version contains database schema modifications, you also need to run this command:

* `heroku run rake db:migrate -a ideamapr-newcity`

On occasion, Heroku appears to not realize that the database schema has changed and needs the app dyno to be manually restarted. Go to the Heroku dashboard for your app, go to the Resources tab, and using the pencil icon for the "web dyno," turn it off and then turn it back on.

This creates a new "remote label" that's pointing to the app called `ideamapr-newcity`. Note that the name of the app on Heroku **doesn't** have to be the same as its label within your Git setup. But it just makes things easier to keep them the same.

