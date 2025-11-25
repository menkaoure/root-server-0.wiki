# Setup the Server
### Setup Firewall (ufw)
```sh
sudo apt update
sudo apt install ufw -y

sudo ufw default deny  # Close all ports by default, then open only those that are needed
sudo ufw allow 3264/tcp  # We open the port for SSH. If you changed the SSH port to something else than 22, replace `ssh` with your port number and /tcp i.e.: sudo ufw allow 2233/tcp
sudo ufw limit 3264/tcp  # Adds a rate limit of 6 attempted connections per 30 seconds to this port to prevent brute force attacks. Same as before, change ssh to your port/tcp if you don't use the default; limits can be changed in the ufw config.
sudo ufw enable  # Enable the UFW service
sudo systemctl enable ufw
sudo ufw status  # Check ufw settings afterwards
```

