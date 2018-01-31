# Welcome to the MobileApp wiki!

### Todo:
-Add page explaining device setup customzation
-Add page explaining making api calls on our vm server
-Add page explaining how ASYNC works

# Common solutions to common problems

### Help! My photon is claimed by someone else and I cant do anything!

The way is clear, my child:
https://github.com/rickkas7/photonreset#resetting-ownership-from-another-user

### Device setup using our app fails to claim the device, photon blinking blue/cyan

Try again. If it still isn't working, try [resetting the claim code](https://github.com/rickkas7/photonreset#resetting-the-claim-code-optional)

### There's some weird code running on the photon that breaks everything

Either flash tinker or flash factory firmware as shown [here](https://github.com/rickkas7/photonreset#resetting-firmware)

### My photon gets claimed, but never goes online (breathing cyan)
Either the internet is being shit again in the lab, or there's too many wi-fi networks saved on the photon. Wait a while, try again using a different access point. If it doesn't work, do a Wi-Fi network reset by holding down SETUP button for 10 seconds, until it starts blinking blue rapidly.
