Suppose you want to add host: https://another-heroku-app.com/, and they have given such credentials to connect their server:
```
username: groupxx
password: pwd1234
```
Since you also want them to connect to your server, suppose you give these credentials:
```
username: group09
password: pwd0909
```
Then, you have to go to /admin after creating a superuser and type the fields as follow:

<img src="https://github.com/3662/cmput404-project/raw/main/doc/servernode-remote-example.png" alt="ServerNode local example" width="500" height="400">

> You must leave _is_local_ field unchecked. Otherwise, they will be able to use the local requests.

