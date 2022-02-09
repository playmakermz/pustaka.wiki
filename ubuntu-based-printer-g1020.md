## type this commend on terminal
```
sudo apt install cups cups-pdf
sudo systemctl restart cups; sudo systemctl start cups ;sudo systemctl enable cups
```

## Using Driver printer from canon

download and ekstrak file dari sini https://asia.canon/en/support/0101091901?model=4469C

## Optional 

```	
sudo apt-get build-dep cups-common libgutenprint-dev gimp-gutenprint
wget https://sourceforge.net/projects/gimp-print/files/gutenprint-5.2/5.2.13/gutenprint-5.2.13.tar.bz2/download
tar xvf download
cd gutenprint-5.2.13
./configure
make
sudo make install
```

- reference : https://seegatesite.com/driver-printer-canon-pixma-g2010-ubuntu/