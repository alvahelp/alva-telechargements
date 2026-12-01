# ALVA pour Linux

ALVA est une application gratuite qui aide un foyer à se préparer aux imprévus : coupure de courant ou d'eau, tempête, inondation, canicule, évacuation.
ALVA est un projet indépendant. Ce n'est pas un service public. C'est une version d'essai : vérifiez l'empreinte du fichier avant de l'installer.

## Télécharger

**[Dernière version](https://github.com/alvahelp/alva-telechargements/releases/latest)**

| Fichier | Pour quel ordinateur ? |
|---|---|
| `ALVA_X.Y.Z_amd64.deb` | PC classique (processeur Intel ou AMD) : c'est le cas le plus courant |
| `ALVA_X.Y.Z_arm64.deb` | Processeur ARM 64 bits |

Pour connaître votre processeur, tapez `uname -m` dans un terminal : `aarch64` = ARM, `x86_64` = Intel ou AMD.

## Installer (Debian ou Ubuntu, 64 bits)

```bash
cd ~/Téléchargements
sha256sum ALVA_*.deb          # à comparer avec l'empreinte de la page de téléchargement
sudo apt install ./ALVA_*.deb
```

ALVA apparaît ensuite dans le menu des applications.

Windows et macOS : https://alvahelp.com/installer/ · Site : https://alvahelp.com · Contact : https://alvahelp.com/contact/
