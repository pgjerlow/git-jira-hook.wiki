# Installation of git-jira hook

The requirements for running the hook is Java 8 Runtime Environment (JRE).

## Installation scripts
install.sh<br>
pre-commit<br>
commit-msg<br>
uninstall.sh<br>

## Changes in global and local git configuration
### Global git config
```
[githook "jira"]
	username = <username used by JIRA>
	password = <password used by JIRA> <- This one is Base64 encoded.
        address = <the address to the JIRA instance> e.g https://jira.yourcompany.com
```

### Local git config
```
[githook]
	language = en
[githook "jira"]
	projectkey = PR
	projectkey = EXAMPLE
	projectkey = ANGRYMEN
```	
## Standard location for the git-jira hook after installation

## Upgrading to a newer version

### Using Nexus repository manager vs local directory

