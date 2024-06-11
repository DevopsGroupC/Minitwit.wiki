# Setting up systems

- Create spaces bucket in Frankfurt
- Setup database
    - Create to databases within the PostgreSQL
        - minitwit-db
        - minitwit-db-staging
    - Setup grafana user in database
        - create new user "grafana"
        - connect via psql  using our admin user
        - set read-only access to grafana user source: "https://acte.ltd/blog/create-read-only-access-postgresql"
- Create access token for terraform with full access
- Create access key for spaces bucket
- Create 2 droplets, reserve IPs, delete droplets
- Update the secrets in GitHub - the ssh keys and DB connection string
- Change the IP address of our monitoring server in the appsetting files to the new reserved IP