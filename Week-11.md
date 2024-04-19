## Follow / unfollow endpoint bug
Based on the following dashboard from http://206.81.24.116/status.html. looks like the dashboard was registering around aaprox 320000 follow/unfollow errors per 4 hours. 
Cause:
- Follow /unfollow endpoint was returning 200 OK, instead of 204 NO CONTENT
- When calling unfollow, if the user is already not following another target user. We were returning 400 BAD REQUEST. According to the original script. we should return 204, regardless.
All issues have been solved and changed accordingly.

## Docker swarm /nginx related
- https://learn.microsoft.com/en-us/virtualization/community/team-blog/2017/20170419-use-nginx-to-load-balance-across-your-docker-swarm-cluster
