# Ignoring tracked files
git rm --cached <filename>

# tree listings
git ls-tree HEAD #or any SHA-1

git ls-tree master^ assets/  #^ 1 Step perivous Commit OR We Use -HEAD~3

# commit log
git log --oneline

git log --oneline -3 # Number you Want

git log --since="2018-06-20"

git log --until="2018-06-20"

git log --since="2 day ago" --until="3 day ago"

git log --author="Name"

git log --grep="Name"

git log SHA1..SHA2 #290d123..acf67866 --oneline 

git log SHA1..SHA2 #290d123.. index.html

git log -p SHA1

git log --stat --sum

git log --graph

git log --oneline --graph --all --decorate

git show SHA-1

git show --format=oneline HEAD~3

# Comparing commits

git diff

git diff  SHA-1

git diff 123gji456 <filenmae>

git diff 3453fgdg..gfjkge4r4 

git diff -b SHA-1..SHA-2

# Viewing and creating branches

cat .git/HEAD

# Creating and switching branches

git checkout -b <nmae>

# Comparing branches

git diff master..new_dev

git branch --merged

# Renaming branches

git branch -m <perivous> <new_branchName>

# Deleting branches

git branch -d -d <nameBranch>

# Merging code

git merge seo_title

# stashed changes

git stash save "msg"

git stash list

git stash show <name> #showw by list command

# Retrieving stashed changes

git stash pop/apply #apply leave copy their 

# Deleting stashed changes

git stash drop <name>
 git stash clear

 