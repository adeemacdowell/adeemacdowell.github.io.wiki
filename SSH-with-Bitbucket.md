https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/#-Set-up-SSH-on-macOS-Linux

cd ~/.ssh

### Create the key
ssh-keygen

### Check if exists
ls (should be 2 keys there)

### Add the public key to Bitbucket
Personal settings

### Check if it worked
ssh -T git@bitbucket.org

### Change the remote URL to your repository
git remote -v (should show the http urls)

git remote set-url origin git@bitbucket.org:tutorials/tutorials.git (get this from clone section of bitucket)

git remote -v (should show the ssh urls)

