![Sales Forecasting: The team's quota, closed won, commit, best case, pipeline and weighted numbers, with a closed won chart and a commit chart by week.](.github/sales-forecasting.png)

# Sales Forecasting

An open source sales forecasting tool for a sales team, with a weekly call from each rep, a team dashboard, quotas by quarter and a week-over-week commit chart. Use the sales forecasting tool as it is, or ask an AI agent such as Claude Code for each change your sales team needs.

**[Run the sales forecasting tool on your machine](https://elements.dev/apps/sales-forecasting)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Rep forecast.** Each rep edits the amount, close date and category of their open deals. The category is Pipeline, Best case or Commit, and each change saves as the rep makes it.
- **Weekly call.** A rep submits a commit number and a best case number for the quarter. The form shows the total of the rep's deals in commit and best case, so the rep can compare the call with the deals.
- **Team dashboard.** A manager sees quota, closed won, commit, best case, pipeline and weighted forecast for the team, with charts of closed won against quota and commit by week.
- **Calls against deals.** A table compares each rep's called commit and best case with the total of their deals. A gap badge says whether the call is over, under or aligned with the deals.
- **Quotas and stages.** A manager sets each rep's quota for a quarter and the probability of each deal stage. The dashboard recalculates the weighted forecast from those numbers.
- **Weekly snapshot.** On Monday at 7am the tool records each rep's numbers for the quarter, so the commit chart has a point for every week.

## Elements

You continue building the sales forecasting tool with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This sales forecasting tool is built with these parts of Elements:

- **Sign-in and sessions.** Manager and rep accounts. A rep sees only the forecast page, and a manager sees the dashboard and the quota page.
- **Channels.** When a rep edits a deal or submits a call, every open manager dashboard receives the change.
- **Jobs and cron.** A cron schedule runs a job every Monday at 7am that records the weekly snapshot.
- **RPC functions.** The browser calls server functions directly to save a deal, submit a call and change a quota.
- **Migrations.** SQL files define the tables and the sample team, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
