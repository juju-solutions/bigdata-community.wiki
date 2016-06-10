# For charms

## Definition of Ready (to review)
 - smoketest action present (*)
 - smoketest action called by amulet test (*)
 - charm pushed to bigdata-dev
 - PRs/sources in leankit ticket
 - A separate JIRA ticket for "emergency bigtop patches" (in apache-bigtop-base/resources)

(*) if you do not have smoke test you should have a good reason why.
Note that your amulet tests can deploy a minimal set of other charms. 

## Definition of Done
 - charm from bigdata-dev promulgated to the store
 - ticket to bigtop for putting the layer upstream
