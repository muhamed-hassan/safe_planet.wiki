TODO ...

Add wikis here as well later

Configure Jira and Git to maintain development history (Commits and PRs) before start working on tickets using `jira_ticket_number` 

Business Analyst 

|

v

Product Owner (type x) AND Java Architect (type y)

|

v

Senior System Admins (Linux Based) AND Junior System Admins (Linux Based)

`If automation model is applied:` Senior DevOps Engineer (Linux Based) AND Junior DevOps Engineer (Linux Based)

|

v

Developers (TODO: add more details later)

|   ^

v   |

Testers (QA Stuff) [NOTE: ticket will be reopened back to Developers based on a certain flow: https://github.com/muhamed-hassan/safe_planet/wiki/Testing-notes-(QA-Tester)]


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