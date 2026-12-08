---
name: weekly-job-search-review
description: Use for a weekly job-search check-in, for example "what should I do this week?"
---

# Weekly job-search review

## Tools
`get_account`, `list_applications`, `update_application_status`, `list_matched_roles`, `get_role`, `save_role`

## Steps
1. Call `get_account`. Say when the pass ends and how many credits are left.
2. Call `list_applications`. Group them by status.
3. List applications with no update for 7 days or more. Suggest a follow-up for each. The user sends it.
4. Ask if any status changed (interview, offer, rejection). Update with `update_application_status`.
5. Call `list_matched_roles` (UK). Show the top 5 with fit and why. Save the ones the user picks with `save_role`.
6. End with 3 actions for this week.

## Never
- Send follow-ups or apply for the user.
- Rank roles with "apply" or "skip". Show the facts.
