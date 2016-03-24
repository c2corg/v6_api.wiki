At several places in the application, emails are sent to the user for authentication.

# Registration

When registering, an unvalidated user is created in the database and an email containinge
a validation link (using a nonce) is sent to the provided address. If the link is clicked
before the expiration date, then the user account is validated. On the contrary, the account
is destroyed.


# Forgotten password

A user may forget her password. In order to regain access to the application, she must
request a password change. The legitimacy of the request is checked by sending her an
email containing a validation link. Once the validation link is clicked, the password
may be chosen freely.