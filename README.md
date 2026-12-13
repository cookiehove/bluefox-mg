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

**Vehicle, van check and close-out.** A field manager (a manager, or crew ticked "Field manager" on the People tab) has to tick which vehicle they are taking when they clock in: one of the vehicles on the owner's Vans list, or "Not driving a company vehicle". It is saved on the clock-in (`time_entries.vehicle_id` / `no_vehicle`) and shows on Crew today and Timesheets. The van check and close-out is on the My day screen: the van checklist and a photo of the back of the van, which clocks out everyone still on that job, and marks the job finished if it is the last day. The manager in charge of a job cannot clock out any other way when a company vehicle was taken to that job that day: the plain Clock out is replaced by "Do the van check to clock out". With no job picked (shop time) and a vehicle taken, the van check clocks out just that person. When two field managers are on the same job, the one with the lower number in People ("1st in charge", `allowed_users.manager_rank`; Mark is 1, David is 2) is in charge: only that person does the van check and close-out, and the other clocks out on their own. Owner and office can always close out. The rules live in the database (`private.van_first`, `private.senior_on_job`, `clock_in`, `clock_out`, `close_out_job`), so an old copy of the page cannot get round them. The owner and office keep the van list on the Van list tab; close-outs show on each job and on Crew today.

**Receipts** can be added to a job by the owner, the office, managers, and crew ticked "Field manager" on the People tab: a picture or screenshot plus the total. They show on each job.

**Reports** is a tab only the owner sees, with five parts:

- *Job by job*: time on the clock (at each person's hourly cost), receipts, van time and the office share, against the price, and against the projection (from the bid, or from the basics typed in for a job that was never bid). "Add a job we won" is here, for referral and email work.
- *Business totals*: the same for a week, month, quarter, half year or year, with overhead taken off.
- *Overhead*: insurance and other running costs, typed in.
- *Vans*: maintenance due and drive time. Typed in until Fleet Chaser data is brought in.
- *Claude's review*: written reviews stored in the `business_reviews` table.

All the numbers behind it (hourly costs, prices, projections, overhead, van log, `job_actuals`) can only be read by the owner's login. When a job that came from a bid is finished, the database writes what it really took into `job_actuals` next to the bid, and keeps it current if hours, receipts or van time change later.

**Photos** is a second owner-only tab: every picture taken in the app (faces at clock in and out, the van at close-out, receipts), sorted job by job (clock in and clock out, then the van, then receipts) or by day, and filterable by date, kind, person and job.

**Paybacks** (owner and office): receipts people paid for out of their own pocket stay on this tab, grouped by person, until the check that paid them back is recorded with its number and date. People who add receipts see what they are still owed on their My day screen.

## Look and feel

All mg pages share one house style with Sales OS: IBM Plex Sans (Condensed for headings and big numbers), brand navy `#0b2a6f`, one blue `#1556d6` for actions. On a computer the jobs page has a sidebar; on a phone it has a top bar and a tab bar along the bottom, with the rest under More.

**Paid drive time.** The owner's rule: the crew is not paid for the first hour of the drive out or the last hour of the drive back. Reports cost travel as the vehicle (hours driven at the van rate) plus paid drive time (each day's paid hours, times the hourly cost of everyone who clocked in on the job that day). `job_travel.paid_hours` holds the exact figure when Fleet Chaser supplies it; otherwise it is hours driven minus 2.

**Jobs with each contractor.** The bids page counts the October 2026 "Jobs done" list plus every job on the Jobs page since, so each bid card and the Contractors tab show how many jobs Bluefox has had with that company.
