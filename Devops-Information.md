### Issue Creation Workflow
Issues are the primary way of distinguishing units of work within development. When development work is to be conducted, an issue describing the work should be created prior to the resulting code being merged in. Creating and resolving an issue should be performed in the following steps:

##### Issue Creation
1. Determine the issue type, referring to the different issue labels defined below. Typically this will be a user story
2. Determine if the issue needs to be parented under any pre-existing issues, such as an epic or spike
3. Create a new issue, selecting the appropriate label and mentioning any related issues within the description of the new issue
   * This is also when you should assign a developer to the issue, if applicable

##### Issue Resolution
1. Create a branch with appropriate naming conventions off main for the purpose of completing the issue in question
2. Developer work occurs, presumably to specifications
3. Push the new branch to remote
4. The remote repo, under pull requests, should indicate that the new branch has been pushed. Create a pull request for it
5. The pull request should describe the work completed, as well as mention the issue being closed preceded by the "closes" keyword. This ensures that completing the pull request will automatically link and close the corresponding issue
6. The pull request is approved and the new code is merged into main


### Labels
This repo utilizes 5 primary labels in order to organize issues.
* Bug - Something isn't working or is producing aberrant/unexpected results. Any deviation between specifications and current behavior should be logged as a bug. Bugs should be parented under the most specific related issue possible. This is so that developers working to fix the bug have the best possible understanding of the work that may have caused it in the first place.
* Documentation - Improvements or additions to documentation
* Epic - Big picture work that needs to be broken into stories and spikes. There should be only a handful of Epic issues, and they should refer to only high-level application behavior that is implemented in a sequence of smaller stories and spikes. Epic issue descriptions should be general and broadly describe core functionality. Epics should typically not be assigned to an individual developer.
* User Story - Smallest unit of work, singular goal to be achieved, an enhancement. These should comprise the majority of expected work, and should reflect very specific requirements. Stories are typically parented under related epics or tech spikes to indicate a relationship between the story and the core functionality or investigation it is related to.
* Tech Debt - Work done for the purpose of improving the codebase for the code's sake. These typically refer to enhancements made to the code to increase its quality via tests or documentation.
* Tech Spike - An investigation with the goal of producing research, design, and prototypes. A spike is typically more vague than a story, and does not necessarily produce results. A spike may only produce a further understanding of the problem. A spike is more about the investigation than anything else. Tech Spikes are typically parented under related epics, and can produce child issues (typically stories) with the purpose of completing or utilizing the work accomplished within the spike.

### Branch Naming Conventions
A branch is named in a pattern as such: issueNumber_issue-description_name

Example: 1_general-issue-description_jdoe