At several places in the application, emails are sent to the user for authentication.

# Registration

When registering, an unvalidated user is created in the database and an email containing
a validation link (using a nonce) is sent to the provided address. If the link is clicked
before the expiration date, then the user account is validated. On the contrary, when the account
is not confirmed during a certain timespan, the account is destroyed.


# Forgotten password

A user may forget their password. In order to regain access to the application, they must
request a password change. The legitimacy of the request is checked by sending them an
email containing a validation link. Once the validation link is clicked, the password
may be chosen freely.