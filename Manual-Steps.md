# Manual Steps
1. Write OS Image on SD card
   
   >_*This project is only test with Ubunut 22.04 LTS_
   * Download [RaspberryPI OS Imager](https://www.raspberrypi.com/software/)

2. Copy ssh keys to Pi for password less authentication
   > Below command should run on your machine(that you connect Pi)
   ```
   $ ssh-copy-id veerendra@192.168.0.120
   veerendra@192.168.0.120's password:

   Number of key(s) added: 1

   Now try logging into the machine, with:   "ssh 'veerendra@192.168.0.120'"
   and check to make sure that only the key(s) you wanted were added.
   ```
   * Add ssh config
   ```
   cat >> ~/.ssh/config <<EOF
   Host atom
     HostName 192.168.0.120
     user veerendra
   EOF
   ```
3. Login into Pi and Set `root` user password
   > Below command should Pi
   ```
   veerendra@atom:~$ sudo passwd
   New password:
   Retype new password:
   passwd: password updated successfully
   ```
4. Make the user `sudoer`
   > Below command should Pi
   
   * Login into pi and run below commands
    ```
    veerendra@atom:~$ MYUSER="veerendra"
    veerendra@atom:~$ echo "$MYUSER ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/$MYUSER
    [sudo] password for veerendra:
    veerendra ALL=(ALL:ALL) NOPASSWD: ALL
    ```
    * Make sure you specify same user and IP in [inventory.yml#L5-L6](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/inventory.yml#L5-L6)
5. (Optional) Sometimes, `eth0` interface won't `up`. Make the `eth0` interface if required
   > Below command should Pi
   ```
   $ sudo ip link set eth0 up
   $ sudo dhclient eth0
   $ ip a show eht0
   ```