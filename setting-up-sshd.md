As the firmware, along with configuration directories, is mostly contained in a squashfs file, nothing in there can be modified. Luckily can an opensshd binary be found outside of the squashfs. It is unconfigured, but provides a script to s et it up.

The generated configuration needs minor customizing. Most important change is the location where public ssh key for password-free authentication is located.

Location of opensshd is in /ac_lib/lib/openssh.

First, a default configuration is generated, along with host keys:

`./sshd_start`

it takes a while for all requirements to be generated. In /ac_lib/lib/openssh/etc can the results be found.

the file  sshd_config in there needs customisation. Open it in an editor. Provided as editor is the busybox interpretation of vi. If you don't feel comfortable with vi, transfer the file, using adb, to your host computer, edit it there, then transfer it back.

In that file, change the line 

`AuthorizedKeysFile       .ssh/authorized_keys`  

to point to a writable absolute location. That location could be on your thumbdrive, or alternatively the same directory you're currently in. In that case would the line read:  

`AuthorizedKeysFile      /ac_lib/lib/openssh/etc/authorized_keys`  

TODO:
- copy public key(s) to authorized_keys file   
- set permissions of authorized_keys file   
- restart sshd  


