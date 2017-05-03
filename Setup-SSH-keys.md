##### Set up SSH keys

1. Create SSH keys on CLIENT (not on the new server): `ssh-keygen -t rsa -b 4096 -f ACME`
2. Add private key to `~/.ssh/` on CLIENT.
3. Edit `~/.ssh/config` on CLIENT. Add entry for new server (IP, key). `ACME` name can be changed to whatever. Should look something like this:
```bash
Host ACME
    HostName 138.XXX.XXX.198
    User root
    IdentityFile ~/.ssh/ACMEkey
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
    IdentitiesOnly yes
    ForwardAgent no
    RemoteForward 52683 127.0.0.1:52698
```
4. Add `ACME.pub` key to SERVER's `/root/.ssh/authorized_keys` (just copy/paste)
5. Edit `/etc/ssh/sshd_config` on SERVER, set `PasswordAuthentication no`
6. Log in to SERVER from CLIENT with `ssh ACME`
