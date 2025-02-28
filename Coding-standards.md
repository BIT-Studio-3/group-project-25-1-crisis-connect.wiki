
> 1.      Code readability and formatting

* 	Write comments describing what the code does. This is especially helpful when we encounter errors or when someone is reviewing the code.
* 	Avoid using an identifier for multiple purposes: Each variable should be given a descriptive and meaningful name indicating the reason behind using it.
* 	Indentation: Proper indentation is very important to increase the readability of the code. 

> 2.      Pull requests

* 	Create a pull request at the beginning of  working a issue . For transparency.
* 	Once you have completed your work , test it first and then notify the group so it can be code reviewed .
* 	If there are merge conflicts , wait until the whole group is there so we can discuss the best way to fix the errors, we do not want to delete any code without consulting others.
* 	Only after a code review can a pull request be merged into the staging branch .
* 	After code  has been merged into the staging branch, test the live website from the staging branch.Then merge to main(production branch)

> 3.      Commits Messages  

The type and description are mandatory, while the scope is optional. The type must be one of the following:
* 	build: Changes that affect the build system or external dependencies
* 	chore: Regular code maintenance, such as refactoring or updating dependencies
* 	ci: Changes to our CI configuration files and scripts
* 	docs: Documentation only changes
* 	feat: A new feature
* 	fix: A bug fix
* 	perf: A code change that improves performance
* 	refactor: A code change that neither fixes a bug nor adds a feature
* 	style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* 	test: Adding missing tests or correcting existing tests
> Here are some examples of conventional commits:
* 	feat(javascript): add a new feature
* 	fix(html): fix a bug
* 	docs(css): update documentation

