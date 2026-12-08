# My Agent – app updates

The My Agent Android app reads this repository to update itself.
It holds only the app file and its version note: no code, no personal data, no keys.
Android installs an update only if it is signed with the owner's private key,
and the app checks each download's SHA-256 fingerprint before installing.
