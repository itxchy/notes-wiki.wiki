# Notes about Ubuntu Linux

[www.askubuntu.com](http://www.askubuntu.com)

## Package Management

#### Search for a Package

- `apt-cache search PACKAGE`

#### Installing & Removing Packages

- To install: 
`sudo apt-get install PACKAGE`

- To uninstall: 
`sudo apt-get remove PACKAGE`

#### Installing & Removing `.deb` Packages

- Install a package:
    `sudo dpkg -i DEB_PACKAGE`

- Remove a package: 
    `sudo dpkg --remove DEB_PACKAGE` OR `sudo apt-get remove PACKAGE`
