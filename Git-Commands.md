## log

To output pretty logs(just first line of commit message), use:

 `git log --pretty=oneline --abbrev-commit`

To only see a certain number of commits, use `-7` after the log command to specify the number of lines, in this case 7

## commit

To amend your previous commit (add changes to it instead of creating a new commit) you can use the `--amend` command. This will allow you to change/update the commit message. If you would like to keep the previous commit message you can use the `--no-edit` flag.

`git commit --amend --no-edit`

## initialize a repository

To initialize a repository in a new directory, ensure you have used the command:

`git init` 

as well as added (`git add .`) and commited (`git commit -m "commit message`). Then you can use:

 `git remote add origin <origin-url-from-github>` 

where the **origin-url-from-git** is the link you typically clone the repo with. If you get an error stating `fatal: remote origin already exists.`, this means an origin for this directory is already in place with git. You need to reassign it using the:

 `git remote set-url origin <origin-url-from-github>` 

You can check on this URL using `git remote -v` to ensure it was updated. Then you can push (you will probably need to do a push -f as your new folder structure and files do not match the current remotes)

## Ignoring Files

* To ignore files or directories, add them to the .gitignore
   * i.e. `build/`, `filename.extension`, `.extension`
* If a file has already been committed and you want to add to gitignore
   * If already pushed to remote, delete file/folder and add to gitignore, then commit
   * If locally commited or added, follow the steps [here](https://stackoverflow.com/questions/54305626/how-to-gitignore-a-particular-java-file-or-any-folder-or-any-xml-file-in-android)
## Trouble Shooting
* `Git Fatal Remote Origin already exists`
   * You can either remove the current origin (i.e. `git remote rm origin` then `git remote add origin git@...`) or you can use a different origin name other than remote