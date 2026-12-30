sudo apt update

sudo apt install -y build-essential dkms linux-headers-$(uname -r) 

cd /media/$USER/VBox_GAs_*

sudo sh ./VBoxLinuxAdditions.run

sudo reboot
