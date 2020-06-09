There will often be times when you need to log into a remote instance that is hosting your Jupyterhub. These instructions should demystify some of that process.

## Requirements
* The private key of the machine you're attempting to access (should be a file ending in `.pem`)`

## Process

1. Log into the hub using the private key. It should be a command like the one below
  * `ssh -i "<PRIVATE_KEY_FILE_NAME>" <INSTANCE_ADDRESS>`
2. Run `sudo -sH` to open up a shell with root access permissions
3. Run `cd /opt/tljh` to navigate to the directory which holds configs related to the hub