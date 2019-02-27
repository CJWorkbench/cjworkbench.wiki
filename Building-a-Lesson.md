# 1. Plan content

**How do we know we're done?**

# 2. Write copy

Leave the `data-test` attributes all-empty.

Verify with outside people: does this lesson make sense? Iterate on it. Incorporate their feedback. **When are we done?**

**Get the slug right. We cannot edit it later.**

Get one of us (not the author) to grammar-check. Check the slug. (Slugs for all lessons in a course must agree.) **When are we done?**

# 3. Any dev: write the `data-test` attributes

We know we are done when:

* [ ] The dev can finish the lesson from scratch.
* [ ] After finishing the lesson from scratch, there are no errors in the Chrome console.
* [ ] The dev is confident there is no way the `data-test` attributes will produce errors in the Chrome console.
* [ ] _Zero_ `data-test` attributes include `JSON.parse()`. (If they do, fix the module with `migrate_params()`: https://www.pivotaltracker.com/story/show/163134383)
* [ ] _Zero_ `data-test` attributes test for menu/radio params with integer values. (If they do, fix the module with a `migrate_params()`:  https://www.pivotaltracker.com/story/show/164280455)

Pivotal: mark as **Finished**.

# 4. Test "as a user"

Someone else with Workbench runs through the entire lesson.

Checklist:

* [ ] Is the slug correct?
* [ ] Can we complete the lesson? Are required Workbench features missing?
* [ ] Does step get finished too "early"?
* [ ] Is the Console error-free in (Chrome/Firefox Developer Tools)?

Pivotal: **Accept**. If there are errors, **Reject**.