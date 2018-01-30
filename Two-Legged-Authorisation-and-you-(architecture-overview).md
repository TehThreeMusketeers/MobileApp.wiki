# Reflect on this image:

![](https://docs.particle.io/assets/images/two-legged-auth-visual-vertical.png)

# How this affects architecture

[This](https://docs.particle.io/guide/how-to-build-a-product/authentication/#two-legged-implementation) is the more comprehensive guide on implementing two legged authorisation. The basic overview is:

We want more control over user devices, stuff like creating groups of devices, controlling them as groups, giving the user the ability to change how they behave without writing code, streamlining the setup process etc. In order to do this, we will use our VM server to put another layer of abstraction between the user, the particle cloud and the photons. To our server, devices can be more than photons - a device can be a light bulb, a light sensor, an alarm, a motion detector etc. This means that in general, we won't be making api calls on the particle cloud directly, it'll mostly be calls on the server, which will then flash/execute the appropriate behaviour on the device.
### Example:
A user registers a new device, uses the app to designate it as an alarm. As far as the cloud is concerned, this is just a photon. Our server knows this device is an alarm, so it flashes the relevant code to it and collects whatever data it needs from it (by making api calls on the particle cloud regarding this particular device)

