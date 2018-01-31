# The way claiming a device works - an overview

_Terminology:
Server - our VM server,
Cloud - the particle cloud_

## Setup steps

1. The user logs in/creates an account with our app

2. Details get sent to our server, which in turn does one of two things:
    * EITHER Creates a shadow account on the particle cloud, returns the newly created user's access token, which we need to do anything on the particle cloud
    * OR if the user is logging in and an account exists, we simply use the user's existing (stored on the app) access token. In case we don't have the access token(for example if user is using someone else's phone to log in), we can ask the server to provide a new access token for the existing user by making an API call (link below for doc).

3. Once we have the access token, we call the method cloud.setAccessToken("token") to inject this access token.

4. We then call the method ParticleDeviceSetupLibrary.startDeviceSetup(context), in order to initialise the setup process, where the user can find their photon in listening mode, claim it and move on with their lives.


## Use cases
There are several different use cases that can happen when a user is trying to claim a device. I've tested some, but not all:

* User tries to claim a device that is registered on our product's devices [page](https://console.particle.io/set-v100/devices), and said device is owned by someone else (works, the app will ask if you want to change the owner to null, this is apparently how it should be according to a particle engineer, might be a way to customize the pop-up window for less panic)

* User tries to claim a device that is registered on our product devices page, and is not owned by anyone (works)

* User tries to claim a device that is NOT registered on our product devices page, and is NOT owned by anyone (not tested, probably won't work, explained in entry below)

* User tries to claim a device that is NOT registered on our product devices page and is owned by someone (Tested, doesn't work. Makes sense as we wouldn't want people piggy backing off our services.)

### Bugs:
Sometimes, the setup process will fail and give you an error message. If this happens and the photon is flashing cyan/blue, then just try the setup again. If the photon is solid/flashing purple, you might have to reset the firmware using [dfu mode](https://github.com/rickkas7/photonreset#resetting-firmware). Basically try anything and everything on that page, sometimes the claim tokens dont get reset on the photons.

If the photon is flashing cyan, that means a server error occurred. Probably the device isn't registered to our [product](https://console.particle.io/set-v100/devices). To do this, follow that link and click add device, figure out the ID of the photon and try setup again.



