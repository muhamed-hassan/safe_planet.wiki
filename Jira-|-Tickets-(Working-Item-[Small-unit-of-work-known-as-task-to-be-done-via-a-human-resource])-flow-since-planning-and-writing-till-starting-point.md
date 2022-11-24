TODO ...

Add wikis here as well later

Must to read: [SDLC](https://en.wikipedia.org/wiki/Systems_development_life_cycle)

Configure Jira and Git to maintain development history (Commits and PRs) before start working on tickets using `jira_ticket_number` 

***

`Business Analyst:` Starting analysis and doing necessary diagrams, then store the result periodically in a specific Git repository to maintain the project's history for future's live documentation.  

|

v

***

Then the `next state` can be started which is start making the wireframes and other related resources via `UI/UX Designer`, then store the result periodically in a specific Git repository to maintain the project's history for future's live documentation.

|

v

***

Then the `next state` can be started which is [Jira's backlog](https://en.wikipedia.org/wiki/Product_backlog) filling via `Product Owner` (Business requirements filling and breaking down to small workable units using finished work from previous state as an attachments in Jira-tickets for more details) AND `Java Architect` (Technical type: like (as a sample and it'll be more detailed upon filling) tasks for `testing-environment` skeleton which will be done via the Senior System Admins [Linux Based], CI/CD pipeline if automated deployment is adopted which will be done via the Senior DevOps Engineers [Linux Based], filling the app's skeleton and connecting components which are done via Senior Java Developers [Backend], filling the app's skeleton and connecting the web-frontend-component which are done via Senior JavaScript Developers [Web-Frontend], filling the app's skeleton and connecting the mobile-frontend-component which are done via Senior Java Developers [Mobile-Frontend])

**The ticket state is [OPEN](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/)**

|

v

***

Then the `next state` can be started which is implementing the tickets from Technical type which done previously via the `Java Architect`.

**The ticket state is [TO DO](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon assigning**

Implementers: 
* Senior System Admins (Linux Based)
* `If automation model is applied:` Senior DevOps Engineers (Linux Based)
* Senior Java Developers [Backend]
* Senior JavaScript Developers [Web-Frontend]
* Senior Java Developers [Mobile-Frontend]

Happy Scenario:

* **The ticket state is [In Progress](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon start working on it**

* **The ticket state is [In Review](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) and assign it to `Java Architect` for auditing**

* **The ticket state is [Under review](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon starting the auditing process via the `Java Architect`**

* **The ticket state is [Approved](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon approval via the `Java Architect`**

* **The ticket state is [Done](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon completion and marked via the `Java Architect`**

Negative Scenario: just use your brain to think about it, you have the ticket's [states](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) to move back the state to the implementer and other cases upon need to maintain good project's history for the future's live documentation

|

v

***

Then the `next state` can be started which is adding features via the `Developers` from the 3 different specializations.

**The ticket state is [TO DO](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon assigning**

Happy Scenario:

* **The ticket state is [In Progress](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon start working on it**

* **The ticket state is [In Review](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) and assign it to a `Senior Developer` for reviewing according to his/her specialization during the daily standup consulting the `Scrum Master (Team Lead)`**

* **The ticket state is [Under review](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon starting the reviewing process via the `Senior Developer`**

* **The ticket state is [Approved](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon approval via the `Senior Developer` according to his/her specialization**

* **The ticket state is [Done](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon completion and marked via the `Senior Developer` according to his/her specialization during the daily standup consulting the `Scrum Master (Team Lead)`**

Negative Scenario: just use your brain to think about it, you have the ticket's [states](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) to move back the state to the implementer and other cases upon need to maintain good project's history for the future's live documentation

|   ^

v   |

***

Then the `next state` can be started which is testing the done features via the `Testers (QA Stuff)`. Hint: To avoid burning out those human resources, they shall start working at the end of each sprint, so they can see a done tickets to start working on, to avoid wasting their time.

At the end of the sprint, when the `Scrum Master (Team Lead)` found done tickets, then he/she has to move it 

**The ticket state is [TO DO](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon assigning**

Happy Scenario:

* **The ticket state is [In Test](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon start working on it**

* **The ticket state is [Completed](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/) upon completion and marked via the `Testers (QA Stuff)` during the daily standup consulting the `Scrum Master (Team Lead)`**

Testers (QA Stuff) [NOTE: ticket will be reopened back to Developers based on a certain [flow](https://github.com/muhamed-hassan/safe_planet/wiki/Testing-notes-(QA-Tester))]

***

Paper based then e-diagram it

Business analyst
1. Backlog filling: product owner (certain type of tickets), java Architect (certain type of tickets) => state:
2. Implementation: => state
3. Verification: => state: in test, transition
...

Jira ticket state to mark it as Done at the end. It is considered as indicator of completion and delivery.

Mention: periodical demos to client at the end of each sprint via the product owner on the testing environment before moving to production upon completion and double checking the full demo on production as well with tea and biscuits 😀

Frontend with state (blocked) when use mocked backend, when backend (rest endpoints) is ready for integration, then move it to state (in progress).
Upon completion move to state (in test)
During the standup do the move by reassigning the ticket as well to the tester (qa) upon notifying the scrum master to reallocate to the resource who has a free working buffer aka availability to start working on a ticket

Legal/Ethical work buffer: ticket by ticket to avoid burning out the human resource and be able to verify the quality and correctness at the end, and be focused not energy drained

Code review request occurs during the standup as well like previous case (state: in review). Assignee is changed to the reviewer person. More details...

Append ui/ux output to frontend tickets 

https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-statuses-priorities-and-resolutions/