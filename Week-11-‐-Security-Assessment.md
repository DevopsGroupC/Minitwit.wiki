### 1. Risk Identification 
#### 1.1 Identify assets (e.g. web application)
- Web application
- Database
- CI / workflow
- Dependencies and libraries (are they updated, or does the versions we use have vulnerabilities?)
- Our GitHub secrets??? (maybe not)
- Access to docker hub (because we share one account) (maybe not?)

#### 1.2 Identify threat sources (e.g. SQL injection)
- Going trough the workflow? (like he talked about in class) (CI pipeline) is this possible?
- Some one getting our user + password to docker hub (because we share it)
- Docker opens up ports ?
- In the database the data is stored as clear text
- Our logs are stored in clear text, and hereby e.g. usernames are exposed

#### 1.3 Construct risk scenarios (e.g. Attacker performs SQL injection on web application to download sensitive user data)

### 2. Risk Analysis (Discuss what are you going to do about each of the scenarios)
#### Determine likelihood
#### Determine impact
#### Use a Risk Matrix to prioritize risk of scenarios

### 3. Improve the Security Of Your System
(Here we are to report on the steps we took to improve the security of our system, based on the vulnerabilities we found in the two steps before)
