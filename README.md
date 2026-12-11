# Installation
1. Mit dem grafischen Installer wie gewohnt installieren. Option: "allow unfree software" zulassen

2. SSH Key Dateien kopieren nach /home/corum/.ssh

3. SSH Key benutzerrechte anpassen
```
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id*
chmod 644 ~/.ssh/id*.pub
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/config
chmod 644 ~/.ssh/known_hosts
```

4. SSH zu GitHub.com testen
```
ssh -T git@github.com
```

5. Git temporär installieren
```
nix-shell -p git
```

6. Git minimal konfigurieren
```
git config --global user.name "nexus-ice"
git config --global user.email "nexusice1234@googlemail.com"
```

7. Git ins Verzeichnis klonen
```
git clone git@github.com:nexus-ice/nixos.git ./
```

# Just Commands zum Updaten des Systems
```
just update-push
just pull-update
just push
```

# NixOs Commands:
```
sudo nixos-rebuild switch
sudo nix-env --list-generations -p /nix/var/nix/profiles/system
sudo nix-env --delete-generations +3 -p /nix/var/nix/profiles/system
sudo nix-store --gc
sudo nixos-rebuild boot
```
# Guides:
https://gnulinux.ch
