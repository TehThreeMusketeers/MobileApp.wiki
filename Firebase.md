# What is Firebase?
<iframe width="412" height="232" src="https://www.youtube.com/embed/sioEY4tWmLI?list=PLl-K7zZEsYLmOF_07IayrTntevxtbUxDL" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

It's a set of [tools](https://firebase.google.com/docs/android/setup?authuser=0) that provide us with useful functionality. We're mostly interested in the [messaging](https://firebase.google.com/docs/cloud-messaging/?authuser=0) service, which allows our server to send notifications to our app, as relevant things happen to the photons in the user environment.

# But how does it work?

Most of the low-level stuff is already dealt with. All we need to do is add Firebase to our project, which is done in the FirebaseService.java class. That class generates a unique Firebase token when the app is launched that identifies that particular phone to our server and the firebase servers. For now, it only differentiates between android devices, not separate users using the same phone. This can be changed, but for now we've not put any dev time into it.

After the token is generated, it's sent to our server using one of the endpoints. Once the server has it, it ties it to the account that was logged in at the time. If the token is refreshed, a PATCH request is made and the token is updated.

## The FirebaseMessagingService 
Handles receiveing messages from the server. Once a message is received, we use the SETNotifications class to convert the message into a visible notification on the user's device.