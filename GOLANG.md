# GOPATH

I am using devenv to override GOPATH, creating a per project go environment.
To do this I set the GOPATH to the base project directory and create
the required directories through command calls:

```
name: tool
repositories:
- name: hasher
  path: src/github.com/example/tool
  url: git@github.com/example/tool
env:
  GOPATH: $HOME/devenv/src/tool
commands:
  - if [ ! -e bin ]; then mkdir bin; fi
  - if [ ! -e pkg ]; then mkdir pkg; fi
shell: bash
```