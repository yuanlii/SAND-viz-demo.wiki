## Deploying with Git

Deploy Heroku tutorial  - [link](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

__Prerequisites__:
- The Heroku CLI - [link](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)
- git 

verify my installation:
```
$ heroku --version
```
log in my heroku account, the command below will pop up a new window for you to enter you account and password on Heroku:
```
$ heroku login
```

cd to project root directory, and create my heroku app:
```
$ cd ~/myapp
heroku create
```

Same as general add, commit and push codes to github:
```
$ git add .
$ git commit -m "My first commit"
$ git push heroku master
```

error message occurs:
```
remote:  !     No default language could be detected for this app.
```
--> seems that heroku cannot detect the language for the web app... (static html built with static data and d3 visualization) TODO: try deploy d3 visualization to Django or Flask or other web app first ...