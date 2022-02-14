# Setting up Github (Linux)
1) First, create an SSH key using the command "ssh-keygen" on Ubuntu. Then copy the public key to a desktop environment, like Windows. This can be done with scp.
2) Go to account settings in Github and add the SSH key.
3) Now create a repo for people to add to.
4) On the Linux box, run the command "git clone git@github.com:[USERNAME]/[REPONAME].git"
5) Change the git config settings so that github knows who is posting with the commands: "git config user.name [USERNAME] && git config user.email [YOUR EMAIL]"
6) To post to the repo, start in the root of the local repo dir and run: "git add . && git push -u origin main"