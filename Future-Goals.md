## General 
- Endpoint to yield known items and their support
- Endpoint to list "sessions" and their prefs

## Rule Quality
- Endpoint to query association rules based on item_id (i.e. ability to confirm we have a rule for a tagged item)
- Add field to association rule to calculate accuracy (i.e. if rule was used as a target, was the reccommendation correct?)
- Aggregate individual rule accuracy up to ruleset to determine overall "quality" of a ruleset
- Aggregate accuracy on a pref up to "session" to get stat on overall success of a session

## Pref Algorithm
- Profile a priori code to ensure it is efficient
- Raise k value to look at larger transaction sets
- "unfold" and de-dupe consequents that are lists of size > 1
- Calculate lift
- Cron operation to generate ruleset (currently a manual process)

## Admin UI
 - audit logs for ruleset generation and auth related things (add user, change password, etc)
 - refresh auth_token on each request to prevent timeout in regular use
 - Allow specifying of tagging



