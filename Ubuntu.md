* [Initial Server Setup with Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04)

## Package Management

* Update local package index: `sudo apt update`
* Install a package: `sudo apt install nginx`

## User Management

* `adduser` to add users
  * [Man Page](http://manpages.ubuntu.com/manpages/bionic/man8/adduser.8.html)
  * [How to Add and Delete Users on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-16-04)
* `groups newuser` to determine the groups a user is in.
* `usermod` adds a user to a group. For example, add `newuser` to the `sudo` group: `usermod -aG sudo newuser`
* An alternative is to use the `visudo` command to edit the `/etc/sudoers` file, which allows you to add `sudo` privileges on a per-user or group basis.
  * [How To Edit the Sudoers File on Ubuntu and CentOS](https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file-on-ubuntu-and-centos)
* Delete a user with `deluser newuser`.
* `su` (Substitute user) allows you to change to another user.

## File Management

* `rsync`: Allows you to copy a directory, preserve the permissions, and modify the file owners.
  * Example: `rsync --archive --chown=phaddad:phaddad ~/.ssh /home/phaddad/`

## Service Management

* `systemctl` and `service` allow you to stop and start services.
** `sudo systemctl stop nginx` or `sudo service nginx stop`
** `sudo systemctl restart nginx` or `sudo service nginx restart`
** `sudo systemctl start nginx` or `sudo service nginx start`
** `sudo systemctl status nginx` or `sudo service nginx status`


## Firewalls

* `ufw app list`: List the profiles of applications that have registered with UFW.
* `ufw allow OpenSSH && ufw enable`: Edit the profile of an application. 
* `ufw status`: See the status of the firewall rules.
* [UFW Essentials: Common Firewall Rules and Commands](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands)