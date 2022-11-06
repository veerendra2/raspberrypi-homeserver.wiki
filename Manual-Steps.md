# Manual Steps
1. Write OS Image on SD card
   
   >_*This project is only test with Ubunut 22.04 LTS_
   * Download [RaspberryPI OS Imager](https://www.raspberrypi.com/software/)

2. Set `root` user password
   ```
   veerendra@atom:~$ sudo passwd
   New password:
   Retype new password:
   passwd: password updated successfully
   ```
3. Make the user `sudoer`
   It is convenient to make user `sudoer`.
   
   * Find Pi's IP in your router's UI dashboard and login into pi and run below commands(In below example it is `veerendra`, but specify your username)
    ```
    veerendra@atom:~$ MYUSER="veerendra"
    veerendra@atom:~$ echo "$MYUSER ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/$MYUSER
    [sudo] password for veerendra:
    veerendra ALL=(ALL:ALL) NOPASSWD: ALL
    ```
    * Make sure you specify same user and IP in [inventory.yml#L5-L6](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/inventory.yml#L5-L6)
4. (Optional) Sometimes, `eth0` interface won't `up`. Make the `eth0` interface if required
   ```
   $ sudo ip link set eth0 up
   $ sudo dhclient eth0
   $ ip a show eht0
   ```