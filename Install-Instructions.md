Linux (Debian based):
```
wget -O /tmp/blizcord.deb https://github.com/Bleuzen/Blizcord/releases/download/0.1.2/blizcord-$(curl -s https://api.github.com/repos/Bleuzen/Blizcord/releases | grep tag_name | head -n 1 | cut -d '"' -f 4).deb
sudo dpkg -i /tmp/blizcord.deb
sudo apt-get -f install
rm /tmp/blizcord.deb
```