# Étape 1 - Installation de Visual Studio Code
Tout d'abord, veuillez installer VSC en vous rendant [ici](https://code.visualstudio.com/download), et si vous préférez utiliser le terminal, rendez vous [ici](https://code.visualstudio.com/docs/setup/linux).

Le plus simple reste d'utiliser [snap](https://snapcraft.io/)
```
sudo snap install --classic code
```

# Étape 2 - GCC

A priori, `gcc` devrait être installé de base. Pour le vérifier, faites:

```
gcc -v
```

Si ça devait ne pas être le cas, entrez les commandes suivantes dans votre terminal:

```
sudo apt-get update
sudo apt-get install build-essential gdb
```