sumber = <https://tutorialforlinux.com/how-to-install-canon-pixma-ts302-ts304-ts305-ts307-on-gnu-linux-distros/>
### Untuk manjaro
1. open terminal
2. install aur package manager
3. ```yay -Sy canon-pixma-lt7500-complete```
(Don’t care if the Package Name do Not corresponds to the Model, it’s only an Identifier given by the Maker.
Furthermore, this Software includes both Printer+Scanner Drivers.
On Prompt try simply to Hit “Enter” and follow with the Default Choices.
In case of any Issue and for further insight see: AUR canon-pixma-lt7500-complete. TS302/TS304/TS305 Driver )
4. ```sudo pacman -Sy cups cups-pdf```
5. ```sudo systemctl start org.cups.cupsd.service```
6. ```sudo systemctl enable org.cups.cupsd.service```
7. buka aplikasi perinter
8. http://localhost:631/admin