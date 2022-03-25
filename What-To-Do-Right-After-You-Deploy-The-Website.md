## Set Up Local Server
1. Create a superuser:
```bash
$ heroku run python manage.py createsuperuser
```
2. Go to /admin
3. Click _Add_ button next to ServerNode
4. For the local server, you only have to fill up _host_ field. Leave the username and password fields empty.
5. Check _is_local_ field.
  - You have to ensure this field is checked. Otherwise, you will get 403 Forbidden for all local requests.


## What to write on _host_ field?

- Suppose the heroku website is https://some-heroku-app.com
- You must write only the domain name:
```
host: some-heroku-app.com
```

## Example

You click SAVE after you fill out the fields like this:

<img src="https://github.com/3662/cmput404-project/raw/main/doc/servernode-local-example.png" alt="ServerNode local example" width="500" height="400">