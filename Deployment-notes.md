# Deployment Notes
## Crude way to get it to work
I can get it to work if I use an app called ​_screen_​, run `rethinkdb` in one screen and `PORT=80 MIX_ENV=prod mix phoenix.server` in the other. The disadvantage of this method is that updates will require the site to go down.

## Using exrm and running rethinkdb as a service
I was unsuccessful in getting this to work but I think it's because when you run [rethinkdb as a service](https://rethinkdb.com/docs/start-on-startup/), I needed to seed the new database. At the time of writing, the seed file does not create the tables `things`, `pairs` and `users`. Therefore, the seed file should be updated to do that.