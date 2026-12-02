DefiDebauchery | 2025-07-11 19:54:57 UTC | #1

Hello! As far as I can tell, I have the site configured to perform checks on any commit. However, only commits via a Pull Request are getting Netlify checks published.

For instance, this commit - https://github.com/beefyfinance/beefy-v2/commit/7631b90175a48909fd8acb6a73a72c504c90592e came from a PR, and has checks.

https://github.com/beefyfinance/beefy-v2/commit/75209dcc520e562682af331a07185af581e8b542 was a direct commit, while checks seemed to have been performed on Netlify, they were not published on this Commit (and thus not broadcasted through our webhooks)

Is there some other setting I'm missing?

---

sid.m | 2024-12-04 22:29:56 UTC | #2

[quote="DefiDebauchery, post:1, topic:131255"]
Hello! As far as I can tell, I have the site configured to perform checks on any commit. However, only commits via a Pull Request are getting Netlify checks published.
[/quote]

You can view your deploy settings here:
https://app.netlify.com/sites/thunderous-cow-9b0405/configuration/deploys#branches-and-deploy-contexts

In order for a deploy preview to be built and checks to be completed, a PR needs to be made to your prod branch / branch deploy.

---

DefiDebauchery | 2024-12-04 23:34:27 UTC | #3

So you're saying Netlify will not operate on direct commits to our dev and production branches? This puts Netlify at a stark disadvantage versus other platforms. Is that something you're open to enabling?

---

hrishikesh | 2024-12-07 13:27:15 UTC | #4

Netlify wiill build and deploy direct commits but checks are added only for PRs. If there's enough demand for this feature we could be open to enabling, but yours is the first request (or maybe less than third) request that I've seen about this.

---

Hanssen0 | 2025-06-23 08:00:14 UTC | #5

Same request here. For some short PRs, I am accustomed to using rebase to merge requests, which can cause the status check to be displayed improperly on the homepage.

This looks like the same problem as https://answers.netlify.com/t/git-notifications-on-non-pull-request-commits/1142. People had this problem six years ago.

---

Hanssen0 | 2025-07-11 13:39:08 UTC | #6

For anyone looking to better integrate Netlify deployments with their GitHub workflow, I've built a simple serverless function to help. It automatically updates commit statuses to reflect your deployment's progress.

Feel free to try out the public demo bot or deploy your own bot:

Try the Bot: https://github.com/apps/netlify-github-status

Deploy Your Own: https://github.com/Hanssen0/netlify-github-status

---
