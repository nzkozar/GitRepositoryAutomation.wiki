Welcome to the GitRepositoryAutomation wiki!

## Roadmap
* Make **check_update_branch** accept another argument, which defines a command to run after a successful pull (example execute PHPUnit tests).
* Make a json configutation file that the **check_update_branch** script will use and parse instead of normal arguments
* Make **check_update_script** parse and use json config file using [jq library](https://stedolan.github.io/jq/)
