This is largely a one-developer demo project.

The main branch is `main`.
The developer will push technical issues directly to `main`.

User Stories will be tracked as Issues labeled `user-story`. They will use the Issue number as their ID number.
A linked branch will be created in GitHub for each User Story worked.
The branch name will begin with `user-stories/`, followed by the branch name GitHub generates for the issue. This will automatically include the Issue number as ID number for the User Story.
For example:

[user-stories/2-user-can-record-api-url-endpoint-with-vulnerability](user-stories/2-user-can-record-api-url-endpoint-with-vulnerability)

(A Pull Request will be raised to merge each completed User Story into `main`.
Since the developer can not approve their own PR on GitHub, in cases of self-approval the developer will merge the User Story branch to `main` locally instead, and then push `main`.)

The User Story Issue should close automatically once its linked branch is merged.