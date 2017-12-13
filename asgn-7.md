## Documentation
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

---

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2595

### Pull request: 
This issue has been shelved for now. See [this](https://issues.apache.org/jira/browse/AIRAVATA-2595?focusedCommentId=16290029&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-16290029) comment by Marcus.

### Git repo: 
https://github.com/neeraj-lad/airavata-php-gateway
#### Branch: `AIRAVATA-2595`

## Setup:
Setup Airavata PGA as per the above instructions.

- Switch to `AIRAVATA-2595` branch
`git checkout AIRAVATA-2595`

## Testing Instructions

- Log into PGA.

- Go to `Admin Dashboard`.

- Go to `Experiment Statistics`.

- In the `Enter Experiment Name to View Summary` enter an experiment substring.

- You should see the relevant experiment below.

![Screenshot of successful search with Experiment Name substring](https://image.ibb.co/c8dTsw/Screen_Shot_2017_12_11_at_14_05_08.png)

 