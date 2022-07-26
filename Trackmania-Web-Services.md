## Overview
We use [Trackmania Web Services](http://developers.trackmania.com/) to fetch the relevant login information for further display in a variety of places.

As per usual with our Nadeo friends, the website is not just HTTP only, it also does NOT support any modern encryption methods neither does it have a valid certificate.

Be aware of that!

## Create an account
To be able to use the TMWS, you'll need an API user. Fortunately, you can create as many as you'd like, free of charge:
1. Go to [Trackmania Developers page](http://developers.trackmania.com/) (HTTP ONLY).
2. Login (button in the top right corner) using your Trackmania account, it does not have to be United.
3. You may have to click a few buttons just to get to the login screen. Remember, the certificate expired back in 2013.
4. Go to "Web Services" tab.
5. Go to "Manage your API users", then "Create a new API user" if you have not created one already.
6. After that is done, click on "Manage" next to the API user you have created in the previous step.
7. Request access to TMF game data.
8. You are all set, make sure you remember your password.
9. Enter your credentials in the `.env` file.

## "I get an error"
Unfortunate. You can email Nadeo about it.
