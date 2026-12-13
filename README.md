# Bluefox MG

The page at mg.bluefoxcleaningsolutions.com, where Bluefox approves bids, records wins and losses, and keeps pricing rules.

- `index.html` is the whole page.
- Sign-in and all data live in the Bluefox MG database. Nothing in this project holds bids, contractor records or passwords.
- Only approved Bluefox logins can read or change anything after signing in.

## The combined app

`app/` is the Bluefox app at mg.bluefoxcleaningsolutions.com/app/. It is a frame with a switch at the top that shows Sales OS (os.bluefoxcleaningsolutions.com) or MG. It holds no data and no sign-in of its own; each page inside it still asks for its own login.

## Jobs, schedule and time clock

`work.html` is the jobs and crew page. Who sees what depends on the person's role in the team list:

- **Crew**: today's job, clock in and out with a photo, the schedule, their own hours.
- **Manager**: the same, plus who is on the clock, jobs, the schedule and everyone's hours (read only).
- **Office and owner**: all of that, plus fixing hours and the bids page. Only the owner adds or switches off people.

Signing in happens on the main page (`index.html`), which sends managers and crew on to `work.html`. Bids, prices and pricing rules can only be read by office and owner logins; that is enforced in the database, not just on the page. Clock times are stamped by the database and clock photos sit in a private store.

Clocking in needs a photo of the person's face every time (the database refuses a clock-in without one).

**Closing out a job** is on the My day screen of anyone allowed to do it: owner, office, managers, and crew ticked "Close out jobs" on the People tab. It records the van checklist and a photo of the back of the van, clocks out everyone still on that job, and marks the job finished if it is the last day. On the earlier days of a longer job people clock out on their own. The owner and office keep the van list on the Van list tab; close-outs show on each job and on Crew today.

**Receipts** can be added to a job by the owner, the office, managers, and crew ticked "Field manager" on the People tab: a picture or screenshot plus the total. They show on each job.

**Reports** is a tab only the owner sees. For every job it adds up time on the clock (at each person's hourly cost), receipts and the office share of the price, and sets that against the price and against what the bid expected. The hourly costs, the office share and any typed-in job prices are stored where only the owner's login can read them.

**Photos** is a second owner-only tab: every picture taken in the app (faces at clock in and out, the van at close-out, receipts), sorted job by job (clock in and clock out, then the van, then receipts) or by day, and filterable by date, kind, person and job.
