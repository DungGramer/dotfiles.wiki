When you set the `core.autocrlf` option or commit a `.gitattributes` file, you may find that Git reports changes to files that you have not modified. Git has changed line endings to match your new configuration.

To ensure that all the line endings in your repository match your new configuration, backup your files with Git, delete all files in your repository (except the `.git` directory), then restore the files all at once.
  
***

__1. Save your current files in Git, so that none of your work is lost.__
```bash
git add . -u
git commit -m "Saving files before refreshing line endings"
```
**2. Add all your changed files back and normalize the line endings.**
```bash
git add --renormalize .
```
**3. Show the rewritten, normalized files.**
```bash
git status
```
**4. Commit the changes to your repository.**
```bash
git commit -m "Normalize all the line endings"
```
---
Read more: [Configuring Git to handle line endings](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings)