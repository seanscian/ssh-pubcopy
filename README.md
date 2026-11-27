# ssh-pubcopy
A macOS zsh function to put a public ssh key into the pasteboard.

Usage
`ssh-pubcopy [host]`

`ssh-pubcopy` uses the `ssh -G` option, Apple Keychain features, and SSH agent identity handling to probe for the SSH keys to be used to connect to a host (if specified), present a menu of those keys, and copy the corresponding public key to the pasteboard, presumably to be inserted to the `authorized_keys` file of a remote system.

The function uses a comment field not (likely) related to any comment stored in the private key. Removing any comment from the private keys is an exercise for the user, probably using `ssh-keygen -c -C '' -f…`

It uses the SSH agent to export the public key, eliminating the need to preserve any `.pub` files.
