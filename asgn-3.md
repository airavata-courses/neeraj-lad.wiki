## Documentation

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2525

### Git repo:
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

### Problem Statement:
An Airavata Experiment is made up of a number of jobs. An experiment which is marked as `Created` or `Completed` could still have `Failed` jobs. The status of jobs was only visible after clicking on the experiment and seeing additional details.

### Solution: 
I needed to modify the `experiment-container.blade.php` to show the additional `Job status` information which was retrieved from code modification in the Backend by Sachin.