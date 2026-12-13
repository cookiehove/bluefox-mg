# Bluefox MG

The page at mg.bluefoxcleaningsolutions.com, where Bluefox approves bids, records wins and losses, and keeps pricing rules.

- `index.html` is the whole page.
- Sign-in and all data live in the Bluefox MG database. Nothing in this project holds bids, contractor records or passwords.
- Only approved Bluefox logins can read or change anything after signing in.

## The combined app

`app/` is the Bluefox app at mg.bluefoxcleaningsolutions.com/app/. It is a frame with a switch at the top that shows Sales OS (os.bluefoxcleaningsolutions.com) or MG. It holds no data and no sign-in of its own; each page inside it still asks for its own login.
