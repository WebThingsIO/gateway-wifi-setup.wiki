
### Follow these steps to test this code on a Mozilla WoT gateway image running on Raspberry PI 

0. Connect to a terminal in your Raspberry PI 
1. Login as superuser `(sudo su)`
2. Browse to `/root/gateway-wifi-setup`
3. Add a remote pointing to this repo `git remote add upstream https://github.com/mozilla-iot/gateway-wifi-setup` and update it it `git fetch && git pull`
4. Merge any appropriate branch or code you might need
5. Delete the file `wifiskip` and remove any network previously configured from `/etc/wpa_supplicant/wpa_supplicant.conf`
6. Restart using `reboot` and the AP `Mozilla WoT Gateway` should start to broadcast, and once you're connected to it, the captive portal will open in your browser on the device you used to connect