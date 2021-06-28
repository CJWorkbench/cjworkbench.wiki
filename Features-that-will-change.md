At Workbench, we do our utmost to preserve your data, your settings and your sanity.

We also learn as we go. We make mistakes. They all follow a similar pattern: we build a feature; people use it; people ask for an enhancement; and we learn there's no way to add that enhancement without sacrifice.

Here is our comprehensive list: all Workbench's current features that we're likely to change.

# Reducing automatic update rates for unpaid users

*The feature*: You tell Workbench to update your workflow periodically when something external (Twitter; an API; a Google Doc) changes.

*What will change*: We'll reduce the number of automated updates you're allowed, if you're unpaid.

*Why*: This feature is expensive! It's really, really expensive. Here's why.

Suppose you log in to Workbench every day and edit your workflow 50 times. We consider you a "power user". You're using Workbench far more than most active users.

Now, suppose that someone else -- let's call her Amy -- builds a workflow and schedules 50 automatic updates per day ... and then she drifts out of contact with us.

Who do you expect will cost us more to serve: Amy, or you? Surprisingly, it's Amy. Automated updates happen at the beginning of a workflow, so Amy's updates are more expensive than yours.

*What if I'm a paid user*? When you subscribe to Workbench, we commit to providing you with the number of updates you pay for. You can keep your plan, even if we someday create other plans for future users who are not you.

# Limiting how long a workflow can process

*The feature*: You give Workbench huge tables and lots of joins, and it takes two minutes to process every step. Your workflow runs for 30 minutes.

*What will change*: We'll reduce the allowed processing time -- especially if you're unpaid.

*Why*: We want Workbench to handle lots of workflows for lots of people.

Right now, Workbench's design has a small loophole: if a user updates a workflow every 15 minutes, and Workbench takes 20 minutes to _process_ that workflow, then Workbench will end up processing that workflow forever.

As of June 2021 Workbench hasn't had this problem yet. But it will; and when it does, we'll close the loophole by stopping workflows that run too long.

*What if I'm a paid user*? When we add this restriction, we'll scan our logs to determine whether you'll be affected. If so, we'll contact you well ahead of time.