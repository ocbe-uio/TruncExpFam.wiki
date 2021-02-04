# Using Git to contribute code

In order to contribute code to TruncExpFam, please create a fork of this repository (instructions [here](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo)).

Once you're setup (i.e., you have cloned your fork to you working computer), you can follow the suggested workflow below to merge your contribution to the main repository.

## Sample Git workflow

Here's a suggestion of a workflow between your local terminal and your fork.

```bash
git fetch  # makes sure your repository sees the latest version of your fork
git pull # syncs the content of your repository with your fork
# make changes to the relevant files in the file editor of your preference
git add -A # stages all changed files to be committed
git commit -m "Fixes Issue #100" # commit changes with a message
git push # sync the changes back to your fork
```

You can often use `git status` and `git log` in between those commands to make sure the files are really moving to the places you intend them to.

After your fork is updated, go to its homepage and there should be a button for issuing a pull request.

## References

The sample workflow above is based on [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/), a workflow model for Git which is well-worth a read!

To make the process faster, we recommend using [GitHub CLI](https://github.com/cli/cli) to fork and create Pull Requests straight from the command line.

# Contributing with ideas and comments

All contributions to the package are welcome! Please open an issue by clicking [here](https://github.com/ocbe-uio/TruncExpFam/issues/new) and describe the bug you found, an idea you had... any observation that you think might improve the package.