Due to recent security news¹, the use of [S/MIME](http://en.wikipedia.org/wiki/S/MIME) will become a company-wide standard. Here’s how to secure your mail with S/MIME:

## Secure Mail with S/MIME Certificates

1. Open https://secure.comodo.com/products/frontpage?area=SecureEmailCertificate
2. Fill in Your Details with company data, using the mail address you want to encrypt at
3. Select Private Key Options: 2048 (High Grade)
4. Provide a sentence (at least 25 characters) as the Revocation Password
5. Uncheck Opt In
6. Accept the Subscriber Agreement
7. Click Next
8. Check Mail
9. Click Click & Install Comodo Email Certificate

### Install Certificate on OS X

1. Double-click the `.p7s` file downloaded above, and choose ‘login’ as Destination Keychain if asked
2. Open Keychain Access.app (if not already open)
3. Search for your email address in the _My Certificates_ section
4. Select the certificate
5. Choose Export Items… from the File menu
6. Save As your ia.net address to Desktop
7. Choose Personal Information Exchange (`.p12`) as the File Format²
8. Provide the same password sentence as in 1.4.
9. If asked for administrator’s password, enter the one that secures your Mac
10. Click OK
11. Restart Apple Mail

### Install Certificate on iOS

1. Make sure the corresponding device has your address enabled for Apple Mail
2. Create a new mail to your own account on your Mac
3. Attach the `.p12` file created in the section above
4. Send the mail
5. Check you Mail on your iOS device
6. Open the email received from your Mac
11. Tap your `.p12` attachment
12. Tap Install
13. Tap Install Now
14. Provide your Passlock Code
15. Enter the password provided in 2.8
16. Tap Next
17. Tap Done

If you are still unable to send encrypted emails on iOS, send yourself a signed email, tap on your name in the From field (should have a lock beside it), view the certificate then install ([ref](https://discussions.apple.com/message/26624790#26624790)).

#### Update Certificate on iOS

Certificates last one year and need to be renewed. After following the procedures above to add your new certificate:

1. Launch Settings
2. Tap Mail, Contacts, Calendars
3. Tap your ia.net account
4. Tap Account under Gmail
5. Tap Advanced
6. Tap Sign and Encrypt by Default under S/MIME, and confirm the new certificate is selected for each

## How to Sign Mail Messages

Signed mail messages are _not encrypted_, but the receiver will notice if someone tinkered with them (e.g. changed the content) on the way. You can send signed messages to anyone. However you can only send encrypted messages to addresses you had a signed conversation before. (Having a signed conversation makes sure you have the other persons public key.)

### Sign Messages on OS X

1. Restart you Apple Mail client to make sure it reloads your keychain
2. Create a new message from your ia.net account
3. Make sure the sign button is visible and shows a check mark

### Sign Messages on iOS

1. Launch Settings
2. Tap Mail, Contacts, Calendars
3. Tap your ia.net account
4. Tap Account under Gmail
5. Tap Advanced
6. Enable S/MIME
7. Tap Sign
8. Enable Sign
9. Choose your ia.net certificate
10. Tap Advanced to go back
11. Tap Account to go back
12. Tap Done


## How to Encrypt Mail Messages

Encrypted mail messages are fully encrypted, i.e. only recipients with a certificate themselves can read them. You can therefore only send encrypted messages to people you have already received a signed message from. Both OS X and iOS will only allow sending encrypted messages to recipients that can read them.

### Encrypt Messages on OS X

1. Create a new message form your ia.net account
2. Make sure to choose a recipient you’ve got a signed message from
3. Make sure the lock button is visible and is closed

### Encrypt Messages on iOS

If you have a recipient’s key installed and the option below active, iOS will automatically encrypt any messages to this person.

1. Launch Settings
2. Tap Mail, Contacts, Calendars
3. Tap your ia.net account
4. Tap Account under Gmail
5. Tap Advanced
6. Enable S/MIME
7. Tap Encrypt
8. Enable Encrypt
9. Choose your ia.net certificate
10. Tap Advanced to go back
11. Tap Account to go back
12. Tap Done

If you want to test if your setups are working, don’t hesitate to send @moritzz encrypted test mails.

* * *

¹ I know some claim security agencies can and will decrypt messages, but even if they do, if we all use S/MIME, their efforts to spy on us will become more cumbersome and expensive.  
² If you can’t choose that option please make sure you search in the My Certificate section and the item you’re trying to export holds a private key, i.e. has a triangle to the left of its icon.  