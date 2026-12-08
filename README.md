
sudo mousepad /etc/nixos/configuration.nix
sudo nixos-rebuild switch

sudo nix-env --list-generations -p /nix/var/nix/profiles/system
sudo nix-env --delete-generations +3 -p /nix/var/nix/profiles/system
sudo nix-store --gc
sudo nixos-rebuild boot

https://gnulinux.ch
# SSH Key benutzerrechte anpassen
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id*
chmod 644 ~/.ssh/id*.pub
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/config
chmod 644 ~/.ssh/known_hosts



#Git temporär installieren
nix-shell -p git

# Git minimal konfigurieren
git config --global user.name "nexus-ice"
git config --global user.email "nexusice1234@googlemail.com"

# Git ins Verzeichnis klonen
git clone git@github.com:nexus-ice/nixos.git ./
