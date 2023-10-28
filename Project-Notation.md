## Issue Naming Convention
https://github.com/users/lyskouski/projects/2/views/1?layout=board

[BP] - Build Process improvements (CI/CD Change)

[NF] - New Functionality

[CR] - Change Request

[RF] - Refactoring

[CI] - Critical Issue

[BF] - Bug Fix

[REF-{number}] - Depends on implementation from the ticket {number}

## Branches Pattern
```
<Issue Type>-<Issue Number> 
```
Sample:
> NF-2

## Commits Pattern
```
[#<Issue Number>] <Issue Name>. <Short Description>

<Description of Change>
```
Sample:
> [#2] [NF] Create main window. Update color schema definition
>
> Make palette responsive to the system configuration

### Commits Comment Patterns
[Summary keywords](https://github.com/joelparkerhenderson/git-commit-message#summary-keywords)