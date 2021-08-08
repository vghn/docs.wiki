```sh
# Generate and print private and public key
wg genkey >/dev/stderr | wg pubkey
# Generate PreShared Key
wg genpsk
# Generate and save private and public key
wg genkey | sudo tee privatekey | wg pubkey | sudo tee publickey

# Troubleshoot
sudo wg show
sudo ifconfig wg0
sudo systemctl status wg-quick@wg0
sudo systemctl restart wg-quick@wg0

# QR Encode config
qrencode -t ansiutf8 < /etc/wireguard/wg-client.conf
sudo bash -c 'qrencode -t ansiutf8 < /etc/wireguard/wg-client.conf'
```
