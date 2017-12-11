## Documentation
### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2509

### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/79

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `AIRAVATA-2509`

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