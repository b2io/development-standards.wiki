Source code is stored on [Github](https://github.com/b2io/) using the [Git](http://git-scm.com/) source control system.

## Table of Contents
  1. [Config](#config)
       1. [Clients](#clients)
       1. [Mergetools](#Mergetools)
       1. [Aliases](#Aliases)
  1. [File to Ignore](#files-to-ignore)
  1. [Commit Hooks](#commit-hooks)
  1. [Workflow](#workflow)

## Config
The [`.gitconfig`](https://github.com/b2io/development-standards/blob/master/source-control/.gitconfig) serves as a global configuration for git across a single machine. It includes configurations for the git user, command line aliases, and mergetool(s).

### Clients
 * Command line - The majority of the team uses command line exclusively.
 * [SourceTree](http://www.sourcetreeapp.com/)

### Mergetools
 * [KDiff3](http://kdiff3.sourceforge.net/)
 * [P4Merge](http://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools)

### Aliases
 * `amend` - Allows for the modification of the most recent commit
 * `aa = add .`
 * `ba = branch --all`
 * `br = branch`
 * `ci = commit` - Commit via vi
 * `cm = commit -m` - Commit with message
 * `co = checkout`
 * `cob = checkout -b` - Create a new branch and checkout
 * `d = branch -D` - Hard delete branch
 * `dc = diff --cached`
 * `hist` - Commit history with dates
 * `last = log -1 HEAD` - Display log for last commit
 * `lg` - More succinct log
 * `puff = pull --ff --ff-only` - To be used instead of `pull` to avoid the creation of a merge branch on `pull`.

## Files to Ignore
## Commit Hooks
## Workflow


