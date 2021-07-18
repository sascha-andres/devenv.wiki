This article outlines the steps required to add a new command

1. Add a new package in internal/interactive/cmds. Give it a good name (like fetch for the fetch command)
2. Add three files in there:
- command.go - Add a command struct with probably no fields
- execute.go - should contain the implementation of Commander:Execute
- is_responsible.go - should contain the implementation of Commander:IsResponsible
3. You may add more files (and functions as required)
4. Add the command to internal/interactive:commands or internal/interactive:repositoryCommands depending on whether the command works on a single repository or the environment
5. Add it to completer in devenv/cmd/interpreter.go
6. Document it in README