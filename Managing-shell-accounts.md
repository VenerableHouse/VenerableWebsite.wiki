All active devs should have shell access to the website server.

# SSH

TODO

## Generating a SSH key (for the client):
```
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

## Server key fingerprint:
```
$ ssh-keygen -l -f /etc/ssh/ssh_host_rsa_key.pub 
2048 05:ed:ca:b3:69:f6:2e:64:b3:5b:3d:d9:88:15:41:a3
```

# Accounts

* All accounts should be members of the "rudds" group as their primary group.
* All inactive accounts should be locked using `usermod --lock --expiredate 1 <username>`.
 * This locks the password (the user cannot authenticate with password) and also expires the account so all other authentication methods (e.g. SSH public key) will not work. The `--expiredate 1` flag sets the expiration to Jan 2, 1970.

## Creating an account:
```
$ useradd -m -g rudds -G sudo -s /bin/bash <username>
```
This creates the account, and gives them the ability to run sudo commands. If this is not desired, omit the `-G sudo` flag.

```
$ chfn <username>
```
This sets their full name, so in case it's ambiguous/no one remembers, an account's owner is identifiable. 

Give them ssh access (they need to send you their public key first):
```
$ mkdir /home/<username>/.ssh
$ cat id_rsa.pub > /home/<username>/.ssh/authorized_keys
$ chmod -R 700 /home/<username>/.ssh
$ chmod 600 /home/<username>/.ssh/authorized_keys
$ chown -R <username>:rudds /home/<username>/.ssh
```

Set up and expire a temporary password, so they must change it the first time they login.
```
$ passwd <username>
$ passwd -e <username>
```
