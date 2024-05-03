Started out working on the terraform script, applying it to the staging server. After successfully using it, the focus was to modify the prometheus to work on a docker swarm. 
We followed a guideline, to make the modifications. 
Then we adjusted the workflow, such that the workflow would be triggered at each commit, with all the new deployments. 
Having everything working, we parameterised the terraform code to work on the production stage as well. There is a need for a few adjustments still. 
At this point the Grafana server is still setup manually.

I 