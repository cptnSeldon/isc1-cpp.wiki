### Étape 1 - Installation de Visual Studio Code
Tout d'abord, veuillez installer VSC en vous rendant [ici](https://code.visualstudio.com/download).

![00_installation](https://i.imgur.com/qZLZuCV.jpg)

Lancez l'installeur, puis suivez les étapes suivantes :

![01_installation](https://i.imgur.com/jykOUJt.png)

![02_installation](https://i.imgur.com/WB84lzz.png)

![03_installation](https://i.imgur.com/9q5wxdH.png)

Visual Studio Code est à présent installé sur votre ordinateur.

### Étape 2 - Installation du plugin C/C++
Veuillez ensuite installer l'extension [```ms-vscode.cpptools```](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) depuis l'onglet *Extensions* (accessible également via le raccourcis ```Ctrl+Shift+x```) qui permet notamment d'utiliser l'[IntelliSense](https://en.wikipedia.org/wiki/Intelligent_code_completion), et plus généralement, qui fournit un support pour les langages C/C++.

![04_ms-vscode-cpptools](https://i.imgur.com/QsocXaF.png)

### Étape 3 - Installation du compilateur ```MinGW```
Afin de pouvoir installer le compilateur ```MinGW```, veuillez vous rendre [ici](https://sourceforge.net/projects/mingw-w64/) et téléchargez l'installeur.

![05_mingw-sourceforge](https://i.imgur.com/IOql5kl.png)

Ensuite, veuillez lancer l'installeur. Normalement une fenêtre système devrait s'ouvrir avec pour message **Voulez-vous autoriser cette application provenant d'un éditeur inconnu à apporter des modifications à votre ordinateur?**, vous devrez évidemment répondre **Oui**.

![06_mingw](https://i.imgur.com/QQwqZzw.jpg)

Puis suivez les étapes suivantes :

![07_mingw](https://i.imgur.com/Ixb0X23.png)

![08_mingw](https://i.imgur.com/80SAPbn.png)

![09_mingw](https://i.imgur.com/wadlJ2I.png)

Le compilateur est à présent installé.

### Étape 4 - Ajout du chemin dans les variables d'environnement de votre ordinateur
Il vous faut ensuite aller sous **Modifier les variables d'environnement système** (et non pas _Modifier les variables d'environnement pour votre compte_ car il vous sera alors impossible d'ajouter le chemin dans ```Path```, les boutons seront alors grisés)

![10_path](https://i.imgur.com/jiWdLsZ.png)

Ajoutez ensuite le chemin qui devrait ressembler à s'y méprendre à celui-là ```C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin``` dans la section ```Path``` des **Variables système**.

![11_path](https://i.imgur.com/T4AYHWa.png)

![12_path](https://i.imgur.com/rAG3Av8.png)

![13_path](https://i.imgur.com/YN7fvxD.png)

### Étape 5 - Vérification
Afin de vérifier que les étapes précédentes se sont bien déroulées, ouvrez un terminal (Ctrl+Shift+Click droit pour ouvrir ```Powershell``` par exemple), ensuite tapez y ```g++ --version``` et ```gdb --version```, vous devriez obtenir le résultat suivant: 

![14_terminal](https://i.imgur.com/prFDSYq.png)

Si toutefois une erreur devais survenir, vérifiez que le chemin que vous avez copié dans ```Path``` soit le bon. Il se peut aussi qu'il faille relancer le terminal ou l'éditeur pour que les changements effectués soient bien pris en compte.