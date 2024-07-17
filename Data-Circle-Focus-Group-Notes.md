# 7/16/2024

_Attended by Aaron, Taylor, Cedric, Elise_

Updates from people:
* The verification UI PR is ready to be reviewed and merged.
* Filter PR is ready for review?

Discussion points:
* Created the [Data Circle charter](https://docs.google.com/document/d/1jyeTyIhoSxoVFaL7FzJ-vacAP5pFFpyEAFdKR8FEy9c/edit?usp=sharing)
* Version 2.0 considerations
  * How do we want to handle unsure vs open vs restricted?
  * How do we want to supplement the data in foraging?
  * Security setup for DBs
  * How do we want to plan out the verification work?

Verification proposal
* If the resource is all good - mark it as verified
* If the resource doesn't exist at all - mark it as inactive
* If it exists and the resource details are wrong - track the correct information in Slack channel
  * #phlask_v2_verification
  * Send along the address and the information to correct
  * After someone from the data team corrects it in the DB, react with a green checkmark
* Leaderboard for motivation

Todos:
- [ ] Write up the process above for others to learn about it, and make the Slack channel
- [ ] Discuss naming and terminology mismatches between the frontend design and database
- https://github.com/phlask/phlask-map/issues/478


# 6/25/2024

_Attended by Aaron, Taylor, and Keon_

What needs to be done:
* Write a document/plan for how team members can help verify resources using the new verification feature
  * What is our desired target percentage verified for the launch?
* Need to merge in Aaron's PR (https://github.com/phlask/phlask-map/pull/458)
* Figure out a Firebase backup plan (can this be done automatically)
* Need to make the other DBs for the other environments (test, beta, prod)
* Can we make some instructions for how to migrate data and make new test DBs?
* What is our plan for migrations?
  * (We need to go and delete the resources with the wrong verified property)
* How do we display resources that have no name and/or address
  * Why do some of these foraging sites not have addresses?
* Filtering feature needs to be implemented
* Can we add back the hours?
* What should the goals be for the new data/admin dashboard?
* Can we display images for a resource?
* Right now, every single resource is pulled down to the client. Filtering is currently managed on the client-side, but it would be nice to filter as part of the API call
* Should we just use MongoDB? Could use Mongo Atlas, or also just move to a real backend and relational database. Could also try Firebase Data Connect, Supabase, etc... lots of options.
* Civic side - TODO(Aaron): Come up with a list of examples and requests for crowdsourcing and new data sources
