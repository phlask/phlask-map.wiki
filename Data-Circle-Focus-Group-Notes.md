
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
