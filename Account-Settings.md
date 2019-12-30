# Table of contents
* [Persist Session](#persist-session)
* [Persist even if browser closes](#persist-even-if-browser-closes)
* [Show unread count badge](#show-unread-count-badge)
* [Show notifications on new emails](#show-notifications-on-new-emails)
* [Peeking](#peeking)
* [Register as mailto: protocol handler](#register-as-mailto-protocol-handler)
* [Clear sessions button](#clear-sessions-button)
* [Delete button](#delete-button)

## Persist Session
If enabled your ProtonMail sessions will be saved to the extension. That way after you close your ProtonMail tab you will be able to restore them clicking on the "Open in ProtonMail" button on the account list: 

<img alt="Shows Open in ProtonMail button" src="https://i.imgur.com/0yO1npX.png" width="402"/>

## Persist even if browser closes
If enabled your ProtonMail sessions will be saved to disk, this way you will be able to restore the sessions even if you close your browser. 

Take into account that your session includes your ProtonMail mailbox password ([hashed](https://en.wikipedia.org/wiki/Cryptographic_hash_function)) so you shouldn't enable it on shared computers.

## Show unread count badge
If enabled it will show a badge of unread messages on the extension icon.

<img alt="ProtonMail extension icon with a red badge" src="https://i.imgur.com/NFr7P5O.png" width="107"/>

## Show notifications on new emails
If enabled you will receive a notification when you receive a new email. You can customize the text of the notification on the global extension settings.

The notification appearance depends on the browser and operating system. Here is how it looks on Firefox (macOS):

<img alt="New email notification" src="https://i.imgur.com/9peaI9c.png" width="354"/>

## Peeking
If enabled the peek view button will be shown on the account list:

<img alt="Peeking button on account list" src="https://i.imgur.com/ss7gBTZ.png" width="406"/>


On the peek view you will be able to read the subjects of unread emails. You will also be able to mark them as read and to open them in ProtonMail.

<img alt="Peeking view" src="https://i.imgur.com/9uwwN0E.png" width="411"/>

## Register as mailto: protocol handler
When clicked the extension will try to register itself as a mailto: handler. That way ProtonMail will be opened when you click a mailto: link such as [mailto:email@example.com](mailto:email@example.com).

After clicking it ProtonMail will open and you will be asked to allow protonmail.com to register a handle: 

On Firefox:

<img alt="mailto: authorization prompt on firefox" src="https://i.imgur.com/NNYIP4B.png" width="1440"/>

On Chromium based browsers:

<img alt="mailto: authorization prompt on chromium based browsers" src="https://i.imgur.com/tFkGs3Z.png" width="345"/>


If you already had a handler or you want to delete it you can do so on the browser handlers settings:

On Firefox preferences on Applications section:

<img alt="mailto: preferences on firefox" src="https://i.imgur.com/PwmiTWB.png" width="694"/>


On Chromium based browsers at chrome://settings/handlers

<img alt="mailto: preferences on chrome" src="https://i.imgur.com/luvXZdx.png" width="721"/>

You can test if it works on the [mailto: test links](https://github.com/gitladen7/protonmail-webextension/wiki/mailto:-test-links) page.

## Clear sessions button
If clicked the stored sessions will be deleted from the extension.

## Delete button
If clicked the email account will be deleted from the extension.