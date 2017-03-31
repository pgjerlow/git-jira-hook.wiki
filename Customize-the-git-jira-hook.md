# Customize the git-jira-hook to your needs
To use the hook there are some properties files that have to be changed according to your JIRA workflow and JIRA issue types. Then the application have to be built and distributed to all members of your team which will deliver code changes.

## issuelinks.properties
This property file contains a list of possible REST names which is used to link JIRA issues together.<br>

**Example:**<br>
`issuelinks=Relates, Blocks, Cloners, Duplicate`<br><br>
In this case it means that every JIRA issue which is either _related_, _blocks_, _is cloned_ or is a _duplicate_ will be accepted by the hook. And the relation will be added to the traceability text of the commit message after execution.

## issuetypes.properties
This property file contains a list of JIRA issue types used at your project and the given statuses which allows a code change to be committed to git. 

To change this file, make sure that you're typing in the issue type name and statuses with the correct capitalizations. Also use comma as separation between mulitple allowed statuses.<br><br>
**Example:**<br>
```
Epic=In Progress, In Review
Story=In Progress, In Review
Improvement=In Progress, In Review
Task=In Progress
New_Feature=In Progress, In Review
Sub-task=In Progress, In Review
Bug=In Progress, In Review
```
In the example above the git hook accepts check-ins for JIRA issues of type Epic which has the status of either _In Progress_ or _In Review_. All other statuses such as To Do or Done are rejected.

## Building the project
The prerequisite for building the git-jira hook is **Maven 3** and **Java 8 JDK** or greater.

To build the project, simply write the command to package everything together: <br>
`mvn clean package`<br>
or even better<br>
`mvn clean install`
