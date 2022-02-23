# Setting up Git on Windows
I went to `git-scm.com/downloads/win` in order to obtain the software that effectively runs a bash shell with git installed. From there, after cloning my repository into my Documents folder, I was simply able to log into my Github account with my credentials. From there, I could add, commit, and push to my repo at will.

# Creating a Key Pair
This is quite easy on Linux, as the ssh-keygen command does all the work for you. I ran the command `ssh-keygen -t rsa -C "sys265"` in order to create a key that was encrypted with RSA, and then I saved the key pair as id_rsa.pub and id_rsa. Then I pushed the public key to my repo on github.