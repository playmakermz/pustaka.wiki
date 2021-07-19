#### Buat User baru
``` pacman --sync sudo ```
```useradd --create-home example_user```
```passwd example_user```
#### User add group
```usermod --append --groups wheel example_user```
```pacman -S vi```
```visudo```
```#uncomment
## Uncomment to allow members of group wheel to execute any command
%wheel ALL=(ALL) ALL
```
#### Test
```su - example_user, whoami, sudo whoami```
#### Refrensi
<https://www.vultr.com/docs/create-a-sudo-user-on-arch-linux>