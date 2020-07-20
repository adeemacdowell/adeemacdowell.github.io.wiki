git config --global user.email "adee.macdowell@gmail.com"

git config --global user.name "Adee Macdowell"

git checkout develop && git fetch && git checkout @{-1} && git rebase develop

--------------------------------

updating git password:

git config remote.origin.url https://you:password@github.com/you/example.git

git config remote.origin.url https://adeemacdowell:xxxxxxxxx@bitbucket.org/birite/knaps.git

git config credential.helper store

----------------------------------

git rebase -i HEAD~5

Where 2 is the number of commits you want to squash

Change <pick> to <squash>


