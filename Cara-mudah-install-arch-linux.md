## Cara mudah install arch linux

masuk kedalam arch linux dan tekan 
```
python -m archinstall guided
or
python -m archinstall 
```
#### Atur pulseaudio
sumber <https://askubuntu.com/questions/879037/pavucontrol-stuck-at-establishing-connection-to-pulseaudio-please-wait>
``` pacman -S pulseaudio, reboot, pulseaudio --check, pulseaudio -D ```
#### Jalankan iwctl
```systemctl --now enable iwd, iwctl```
