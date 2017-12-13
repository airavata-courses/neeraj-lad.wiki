## Assignment 3

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2525
#### Branch: `job-status-integration`

### Problem Statement:
An Airavata Experiment is made up of a number of jobs. An experiment which is marked as `Created` or `Completed` could still have `Failed` jobs. The status of jobs was only visible after clicking on the experiment and seeing additional details.

### Solution: 
I needed to modify the `experiment-container.blade.php` to show the additional `Job status` information which was retrieved from code modification in the Backend by Sachin.

---

## Assignment 4

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2561
### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/74
#### Branch: `flexi-exp-summary-view`

### Problem Statement:
Sudhakar wanted a way to view the `Experiment Summary` table in a flexible manner. He wanted the option of choosing to view specific table rows like `Experiment Name`, `Project`, `Owner`, `Wall Time`, etc as per his choice rather than having to see all this information at once.

### Solution:
I added checkboxes in `experiment-info.blade.php` to store the view state of these rows. If the user has clicked a checkbox, the corresponding table row is visible in the `Experiment Summary` table.

![Screenshot of Experiment Summary Table with Flexible Views](https://user-images.githubusercontent.com/16287470/31645812-1902e532-b2cc-11e7-9b9f-a71a2d08a1b2.png)

---

## Assignment 5

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2509
### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/79
#### Branch: `AIRAVATA-2509`

### Problem Statement:
Emails sent by Airavata were not reaching the users.

### Solutions:
I did two things in this task:

**1. Make sure users enter the correct emails:**

I modified the `Create New Test Drive Account` page to add another input box `Email (again)` and add validation code to make sure `Email` and `Email (again)` fields match. So the users need to enter their email address twice. If there is a mis-match, the user needs to fill the form again. I had to make these changes in `create.blade.php`.


**2. Use the first and last name of the user while sending mail:**

If while sending the emails via PHPMailer() only the email address is user, there is a probability that Email service providers like GMail or Yahoo Mail might mark those mails as spam. To reduce the likelihood of this, we can add first name and last name along with the email. I had to make changes in `EmailUtilities.php` so that first and last name were sent along with the email addresses, whenever a mail needed to be sent.

![Screenshot of new 'Create New Test Drive Account' page](https://user-images.githubusercontent.com/16287470/32920762-9379c2e2-caf8-11e7-829c-167b038d1806.png)

![Screenshot of email details](https://user-images.githubusercontent.com/16287470/32920670-2ecd2668-caf8-11e7-9102-f412b4aeb04e.png)

---

## Assignment 6

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2561
### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/78
#### Branch: `flexi-exp-summary-view`

### Problem Statement:
Sudhakar wanted a way to view the `Experiment Summary` table in a flexible manner. He wanted the option of choosing to view specific table rows like `Experiment Name`, `Project`, `Owner`, `Wall Time`, etc as per his choice rather than having to see all this information at once. This assignment focusses on how to store these preferences persistently.

### Solution:
To store the user preferences persistently, there were the following choices:

**1. Store them in the Registry:** This enables us to use the same preferences on all platforms which is attractive to the user. Since the user preferences are not stored currently in any manner, this would require significant work with the Registry. It is debatable if simple user preferences like this are critical enough to store in the Registry.

**2. Create a Microservice which has its own database for user preferences:** All platforms being able to access this microservice to get the user preferences is a big plus here. This also gives uniform interface across all platforms like the first approach. This can be branched off into a considerable project which stores more user preferences and uses them to do other things like draw insights, pre-populate settings for users, etc.

**3. Store the preferences in Session object:** This does not require significant changes on the backend to perform small UI changes like this. The disadvantage being info is lost when the session expires and the user would need to set preferences on different platforms locally.

I decided to go ahead with the third approach. I used HTML localStorage to store the view state of the checkboxes. Now the user does not have to un-select the checkboxes repeatedly every time they view the `Experiment Summary`.

![Screenshot of Experiment Summary Table with Flexible Views](https://user-images.githubusercontent.com/16287470/31645812-1902e532-b2cc-11e7-9b9f-a71a2d08a1b2.png)

---

## Assignment 7

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2571
### Pull request: 
https://github.com/apache/airavata-php-gateway/pull/80
#### Branch: `AIRAVATA-2571`

### Problem Statement:
Currently in Admin Dashboard --> Users all the users are listed. We could see the username and can search using username, first name, last name and email.
The new requirement is to have email verified also appear for each user. This helps gateway admins to troubleshoot when users inform gateway access issues.

### Solution:
I modified `Keycloak.php` to return `emailVerified` information along with other information like `username`, `firstName`, etc. Used this `emailVerified` information to add another column `Email Verified` in `manage-users.blade.php`.

![Screenshot of 'Users' table with 'Email Verified' column](https://user-images.githubusercontent.com/16287470/32970279-57f85af8-cbb6-11e7-9a10-b50789324fdc.png)

### Jira: 
https://issues.apache.org/jira/browse/AIRAVATA-2595
### Dev List:

### Pull request: 
This issue has been shelved for now. See [this](https://issues.apache.org/jira/browse/AIRAVATA-2595?focusedCommentId=16290029&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-16290029) comment by Marcus.
#### Branch: `AIRAVATA-2595`

### Problem Statement:
Sudhakar wanted to search experiments using `Experiment ID` substring in the `Experiment Statistics` page. 

### Solution:
After talking with Marcus, we decided to implement the search using `Experiment Name` since there is already support for search experiments using `Experiment Name` substring. I added another function `getExperimentByNameSubstring()` inside `AdminController.php` which makes a call to `get_expsearch_results_with_pagination()` and then makes a view using `experiment-container.blade.php`. `getExperimentByNameSubstring()` is called from `manage-experiments.blade.php`.

![Screenshot of successful search with Experiment Name substring](https://image.ibb.co/c8dTsw/Screen_Shot_2017_12_11_at_14_05_08.png)

---

### Dev List:
https://www.mail-archive.com/dev@airavata.apache.org/msg11780.html

https://www.mail-archive.com/dev@airavata.apache.org/msg11680.html

https://www.mail-archive.com/dev@airavata.apache.org/msg11672.html
