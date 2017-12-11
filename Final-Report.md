## Assignment 3

### Jira:
Link: https://issues.apache.org/jira/browse/AIRAVATA-2525

### Git Repo:
https://github.com/neeraj-lad/airavata-php-gateway
### Branch
job-status-integration

## Setup

- [Install](https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+02+-+Locally+installed+PGA+with+Hosted+Airavata#Tutorial02-LocallyinstalledPGAwithHostedAiravata-InstallingPGAonCentOS) PGA locally.

- Clone my fork of airavata-php-gateway repo locally.
`git clone https://github.com/neeraj-lad/airavata-php-gateway` 

- Switch to the 'flexi-exp-summary-view' branch.
`git checkout flexi-exp-summary-view`

- Point the DocumentRoot and Directory to the `public` directory of your locally clone git repo inside `httpd-pga.conf` as:
```
<VirtualHost *:8080>
     DocumentRoot <link-to-airavata-php-gateway>/public
     <Directory "<link-to-airavata-php-gateway>/public">
       DirectoryIndex index.php
       AllowOverride All
       Require all granted
     </Directory>
</VirtualHost>
```
- The PGA should be running at `localhost:8080` now.

### Work done
- [x] Setting up the local environment
- [ ] Add the code logic
- [ ] Push changes to fork
- [ ] Pull request to dev branch

---

## Assignment 4

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2561

### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/74

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `flexi-exp-summary-view`

## Setup

- [Install](https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+02+-+Locally+installed+PGA+with+Hosted+Airavata#Tutorial02-LocallyinstalledPGAwithHostedAiravata-InstallingPGAonCentOS) PGA locally.

- Clone my fork of airavata-php-gateway repo locally.
`git clone https://github.com/neeraj-lad/airavata-php-gateway` 

- Switch to the 'flexi-exp-summary-view' branch.
`git checkout flexi-exp-summary-view`

- Point the DocumentRoot and Directory to the `public` directory of your locally clone git repo inside `httpd-pga.conf` as:
```
<VirtualHost *:8080>
     DocumentRoot <link-to-airavata-php-gateway>/public
     <Directory "<link-to-airavata-php-gateway>/public">
       DirectoryIndex index.php
       AllowOverride All
       Require all granted
     </Directory>
</VirtualHost>
```
- The PGA should be running at `localhost:8080` now.

## Testing Instructions:

- Log into PGA.

- Go to `Experiment Statistics`.

- Select a range which has some experiment data. Example: 1/12/2017 to 11/12/2017 and `Get Statistics` for them.

- Select experiment which you wish to view the details of.

- You should be able to filter the `Experiment Summary Table` using the checkboxes on top.

![Screenshot of Experiment Summary Table with Flexible Views](https://user-images.githubusercontent.com/16287470/31645812-1902e532-b2cc-11e7-9b9f-a71a2d08a1b2.png)

---

## Assignment 5

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2509

### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/79

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `AIRAVATA-2509`

## Setup

- See above.

## Testing Instructions:

### Part 1: Modifying the `Create New Test Drive Account` page

- Create a new Test Drive account if you don't have one.

- You should see a `Email (again)` field.

- If you enter mismatching email you cannot create a new account.

- If there is mistake in the email or password, then you need to enter both email and password again. Earlier the email field would be pre-populated.

- Forcing the user to enter email twice and re-enter on making mistakes, makes sure that the user won't enter incorrect email.

![Screenshot of new 'Create New Test Drive Account' page](https://user-images.githubusercontent.com/16287470/32920762-9379c2e2-caf8-11e7-829c-167b038d1806.png)

### Part 2: Modifying the way emails are sent

- Click `Forgot password` and enter your `username`.

- You should receive a mail on your registered email account.

- Make sure that the `To` field at the top displays you name and email in the format `Firstname Lastname <email_address>`.

- Sending the emails as `Firstname Lastname <email_address>` rather than just `<email_address>` reduces the probability of them being marked as spam.

![Screenshot of email details](https://user-images.githubusercontent.com/16287470/32920670-2ecd2668-caf8-11e7-9102-f412b4aeb04e.png)

---

## Assignment 6

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2561

### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/78

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `flexi-exp-summary-view`

## Setup

- See above.

## Testing Instructions:

- Log into PGA.

- Go to `Experiment Statistics`.

- Select a range which has some experiment data. Example: 1/12/2017 to 11/12/2017 and `Get Statistics` for them.

- Select experiment which you wish to view the details of.

- You should be able to filter the `Experiment Summary Table` using the checkboxes on top.

- The state of the checkboxes (and consequently the table filtering) persists even if the user logs out. 

- The checkbox state is lost if the user clears their cookies.

![Screenshot of Experiment Summary Table with Flexible Views](https://user-images.githubusercontent.com/16287470/31645812-1902e532-b2cc-11e7-9b9f-a71a2d08a1b2.png)

---

## Assignment 7

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2571

### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/80

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `AIRAVATA-2571`

## Setup

- [Install](https://cwiki.apache.org/confluence/display/AIRAVATA/Tutorial+02+-+Locally+installed+PGA+with+Hosted+Airavata#Tutorial02-LocallyinstalledPGAwithHostedAiravata-InstallingPGAonCentOS) PGA locally.

- Clone my fork of airavata-php-gateway repo locally
`git clone https://github.com/neeraj-lad/airavata-php-gateway` 

- Switch to the 'AIRAVATA-2571' branch
`git checkout AIRAVATA-2571`

- Point the DocumentRoot and Directory to the `public` directory of your locally clone git repo inside `httpd-pga.conf` as:
```
<VirtualHost *:8080>
     DocumentRoot <link-to-airavata-php-gateway>/public
     <Directory "<link-to-airavata-php-gateway>/public">
       DirectoryIndex index.php
       AllowOverride All
       Require all granted
     </Directory>
</VirtualHost>
```
- The PGA should be running at `localhost:8080` now

## Testing Instructions

- Log into PGA.

- Go to `Admin Dashboard`.

- Go to `Manage User Access`.

- You should now an `Email Verified` column in the `Users` table.

![Screenshot of 'Users' table with 'Email Verified' column](https://user-images.githubusercontent.com/16287470/32970279-57f85af8-cbb6-11e7-9a10-b50789324fdc.png)

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2595

### Pull request: 

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `AIRAVATA-2595`

## Setup:

- See above.

## Testing Instructions

- Log into PGA.

- Go to `Admin Dashboard`.

- Go to `Experiment Statistics`.

- In the `Enter Experiment Name to View Summary` enter an experiment substring.

- You should see the relevant experiment below.

![Screenshot of successful search with Experiment Name substring](https://image.ibb.co/c8dTsw/Screen_Shot_2017_12_11_at_14_05_08.png)
