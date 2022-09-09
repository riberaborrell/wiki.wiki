# Concepts

client-server model: multiple clients request and receive service from a centralized server. The client is the object which request things and the server is the one who answers to such petitions. 

~/.ssh/authorized_keys: list of authorized public keys of clients. It belongs to the server.
~/.ssh/known_hosts

# Config

sshd_config file
```
X11Forwarding yes
X11DisplayOffset 10
PrintMotd no
PrintLastLog yes
TCPKeepAlive yes
```