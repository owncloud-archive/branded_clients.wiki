# GENERAL

**Official documentation for using ownBrander and releasing the apps**
https://doc.owncloud.com/branded_clients/

- https://customer.owncloud.com/owncloud/public.php?service=files&t=4a6736c86c447310e59d6f22ade75e8a this is the branding document, however, not all the options are included, just the ones that a regular user has access too. For instance, what is not included? SAML authentication

- Have a look at Carla documentation about ownBrander, https://doc.owncloud.com/branded_clients/

### # As a ownBrander user, I want to be able to log in to different ownCloud servers, can i?
Answer, MAYBE, steps:

1. Send a mail to Matt asking whether is ok
2. If he says YES, we (GCX, Michael or Illyias) have to add this customer to the "advanced" group
3. They will have more options, some of them are 
* being able to leave empty the server url 
* being able to enter any server url being this editable

# ownBrander messages

![Error no certificate](https://s3.owncloud.com/owncloud/index.php/s/urBiBpUWNobUqvP)

Generating the iOS app implies that we have first of all to have some certificates from the client. If they have not sent these certificates, the admin (aka Raquel) won't have included some details on ownBrander (only visible for admin, Illiyas and Michael see it too)

In addition to the provisioning profiles, the p12 is needed, You have to download the ios_distribution.cer and then the p12 is obtained from the distribution certificate, you just have to open the keychain tool, select the distribution certificate, on the menu, select file, inside there is an option export, on the new menu open, select file format, p12 and the p12 is generated.

# APPS DISTRIBUTION
## General
### Time to market
**iOS** Apple has to review and approve the app, this usually takes between 1 and 2 weeks
**Android** Once you publish the app, it is available for users within some hours

## iOS

### Certificates

- Official documentation: https://doc.owncloud.com/branded_clients/branded_ios_app/index.html

- Needed for the iOS app to be generated: p12 + provisioning profiles: https://customer.owncloud.com/owncloud/public.php?service=files&t=7ff92d2f77e4954b676fe8037967b17e

- Needed for the **customer** for them to release the app: https://customer.owncloud.com/owncloud/public.php?service=files&t=712480d5bcfca005a66224ab09b81908


### The product contains cryptography, and whether it classifies for export exemptions.
No, the product does not contain cryptography.
Although the app is ready to connect via SSL, this does not imply that the app includes any cryptography


###  How does the app utilize Document Picker and File Provider extensions? 
The ownCloud app takes advantage of the Document Provider extensions so that those apps that act as Document Picker may access to the ownCloud data, edit it and then changes are automatically uploaded back to the ownCloud server.

### Please revise your app to provide audible content to the user while the app is in the background or remove the "audio" setting from the UIBackgroundModes key.
Sometimes, usually, the first time that a customer is publishing the app, it is rejected because it is included the background mode, Apple rejected it because in the past some apps used this trick to avoid the app to be fully closed. Howerver, the ownCloud app used it only when music is played. This may be checked by Apple reviewers, what Holger suggests is to be proactive, instead of waiting for the app to be rejected because of that, adding an explanation line, something such as: You may notice that the app is ready to play music not only in foreground but also in background, for you to test it we have uploaded to the test account the file XXX


### Content Rights - Does your app contain, display, or access third-party content?
If the branded app has the help option enable, the answer is yes. Within the help, we are having access to an external web
Otherwise, no


### Does this app use the Advertising Identifier (IDFA)? 
No, no ads at all


## Android

## Client
ownBrander has only an option to sign the windows client. What happens with Mac OS X sync client? Do we sign it always with "ownCloud Inc." certificate? YES, by default and for the moment, the mac client is always signed with the ownCloud certificate.

