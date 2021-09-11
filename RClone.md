```sh
# MAC OS
brew install --cask macfuse
curl https://rclone.org/install.sh | bash

# Mount Folder
mkdir -p /tmp/tests
rclone mount BoxEncVDS: /tmp/tests

# WEB GUI
rclone rcd --rc-web-gui
rclone rcd --rc-web-gui --rc-addr 192.168.10.10:5572
```
