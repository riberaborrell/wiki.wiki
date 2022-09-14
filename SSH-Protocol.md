# Concepts

* client-server model: multiple clients request and receive service from a centralized server. The client is the object which request things and the server is the one who answers to such petitions. 

* authorized keys ("~/.ssh/authorized_keys"): list of authorized public keys of clients. It belongs to the server.
* known hosts ("~/.ssh/known_hosts"):

# X11 forwarding
* X11 forwarding needs to be enabled on both the client side and the server side.
* On the client side, the -X (capital X) option to ssh enables X11 forwarding.
* On the server side, X11Forwarding yes must be specified in "/etc/ssh/sshd_config"

* sshd configuration file ("/etc/ssh/sshd_config"):
```
X11Forwarding yes
AllowAgentForwarding yes
X11DisplayOffset 10
PrintMotd no
PrintLastLog yes
TCPKeepAlive yes
```
* after ssh -X DISPLAY and XAUTHORITY variables should be properly set. If it is not the case ssh is not forwarding the X11 connection.
* test by checking if the output of ssh -v -X contains Requesting X11 forwarding
* X11Forwarding and tmux: https://superuser.com/questions/610313/x11-forwarding-doesnt-work-with-multiple-tmux-sessions

# ssh

* how to open the zsh shell directly after ssh?

Careful! If there's an echo or command that outputs anything, it will break the SCP protocol.