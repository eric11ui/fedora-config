C'est encore plus simple ! Si tu ne veux pas qu'il se lance au démarrage, il suffit de ne pas créer le lien dans `autostart` (ou de le supprimer si tu l'avais déjà fait) et de garder uniquement le fichier dans `~/.local/share/applications/`.

### 1. Créer le fichier dans le menu des applications

Enregistre le fichier .desktop à cette emplacement `~/.local/share/applications/tastytunes.desktop` :

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=TastyTunes
Comment=Contrôleur de bureau pour Cambridge Audio StreamMagic (MXN10)
Exec=/home/eric/Documents/AppImages/TastyTunes-x86_64.AppImage
Icon=/home/eric/Documents/AppImages/TastyTunes-x86_64.png
Terminal=false
Categories=AudioVideo;Audio;Player;
StartupWMClass=TastyTunes

```

### 2. Mettre à jour le menu des applications

Exécute cette commande dans le terminal pour que Fedora indexe immédiatement l'application dans ton menu :

```bash
rm -f ~/.config/autostart/tastytunes.desktop
update-desktop-database ~/.local/share/applications/

```

L'icône **TastyTunes** apparaîtra aussitôt dans la grille d'applications (et dans la catégorie **Son et vidéo**), prête à être épinglée à ton dock ou lancée à la demande.