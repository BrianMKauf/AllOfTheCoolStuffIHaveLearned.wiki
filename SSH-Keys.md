# Git ssh key setup

1. First thing you will need to do is generate an ssh-key:
 ` ssh-keygen -t rsa -b 4096 -C "email"`
1. Then, the generation will create a public key, you can typically find this in xxx.pub, copy this and add it to your git ssh keys in your settings of github