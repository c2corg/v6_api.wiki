How does it works :

There is no graphical interface to add new SSO keys, connect directly to the postgresql server , example:
```
psql -d c2corg -c "INSERT INTO users.sso_key("domain", "key") VALUES ('pro-montagne', 'mykey');"
```

Now suppose an external service, named *example.com*, want to create/authenticate a user in c2c domain.
The *example.com* server send a POST request to `/sso_sync` with following data:
- sso_key: the_example_dot_com_sso_key
- external_id: 999
- email: newuser@external.domain.net
- username: newuser (mandatory only for not existing users)
- name: New User (defaults to username)
- forum_username: NewUser (defaults to username)
- lang: fr  (mandatory only for not existing users)

The C2C API server checks the SSO key.
If the SSO key is recognized, it will search for the user by `external domain` and `external_id`.
If not found, it will search for it by `email`.
If not found, it will create it, returning an error for already used `username` or `forum_username`.
If everything go fine, the C2C server returns an authentication url with a token valid for only this user and for the next 10 minutes.

The external service server insert, in response to the browser, a hidden iframe to that url.

So the browser will send a GET request to `/sso_login`.

The C2C api server will check the token and authenticate the user, returning a redirection the forum.

The browser send a request to the forum.

The browser is now authenticated everywhere.