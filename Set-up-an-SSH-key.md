https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/

$ ssh-keygen 

Generating public/private rsa key pair.

Enter file in which to save the key (/c/Users/emmap1/.ssh/id_rsa):

Created directory '/c/Users/emmap1/.ssh'.

Enter passphrase (empty for no passphrase):

Enter same passphrase again:

Your identification has been saved in /c/Users/emmap1/.ssh/id_rsa.

Your public key has been saved in /c/Users/emmap1/.ssh/id_rsa.pub.

The key fingerprint is: e7:94:d1:a3:02:ee:38:6e:a4:5e:26:a3:a9:f4:95:d4 emmap1@EMMA-PC     

4. List the contents of .ssh to view the key files.

You should see something like the following:

$ dir .ssh 

id_rsa  id_rsa.pub     

The command displays two files, one for the public key (for example id_rsa.pub) and one for the private key (for example, id_rsa). 