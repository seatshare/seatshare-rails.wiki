The site is currently deployed to Heroku. You need to be added as a contributor on Heroku for the `seatshare-app` application to deploy changes. You will also need to install the [Heroku Toolbelt]().

    $ cd /path/to/cloned/repository
	$ heroku git:remote -a seatshare-app
    $ git push heroku master

You can similarly obtain the config variables for the application by running:

    $ heroku config

This is useful for completing your `./config/local_env.yml` file.