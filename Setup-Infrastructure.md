# Setting up systems

- Create spaces bucket in Frankfurt
- Setup database
    - Create to databases within the PostgreSQL
        - minitwit-db
        - minitwit-db-staging
    - Setup grafana user in database
        - create new user "grafana"
        - connect via psql `psql postgresql://doadmin:AVNS_TNhBEqUMNxBItXymMFF@minitwit-db-do-user-15849659-0.c.db.ondigitalocean.com:25060/minitwit-db?sslmode=require` using our admin user
        - set read-only access to grafana user source: "https://acte.ltd/blog/create-read-only-access-postgresql"
- Create access token for terraform with full access
- Create access key for spaces bucket
- Create 2 droplets, reserve IPs, delete droplets