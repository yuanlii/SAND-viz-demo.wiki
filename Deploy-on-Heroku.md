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