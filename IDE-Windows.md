# Prise en main de l'éditeur sous Windows

## Étape 1
Commencez par créer le dossier dans lequel vous mettrez vos exercices de C++, à l'endroit que vous voulez sur votre ordinateur.

Si vous le faites directement en utilisant le terminal, ouvrez le à l'emplacement que vous aurez choisi (par exemple ```Ctrl+Shift+Click-droit``` pour ouvrir ```Powershell```) puis créez l'arborescence du dossier de projets:
```
//création des dossier et sous-dossier

mkdir Exercises
cd Exercises
mkdir HelloWorld
cd HelloWorld

//ouverture de VSC, possible uniquement si le chemin a été mis préalablement dans les variables d'environnement

code .
```

Autrement, vous pouvez ouvrir VSC depuis la barre de recherche de Windows et ouvrir votre dossier:

![15_open_folder](https://i.imgur.com/hs28NZ6.png)

Et vous pourrez ensuite créer vos dossier et fichier en faisant un click droit dans l'explorateur de fichier à gauche (```Ctrl+Shift+E```):

![16_create_folder](https://i.imgur.com/bgE7dMj.png)

## Étape 2 - Hello World
Maintenant que votre arborescence est établie, vous pouvez ajouter ```helloWorld.cpp``` dans le dossier ```Exercises\HelloWorld```

 ![17_helloWorldCPP](https://i.imgur.com/QHFmYEM.png)

__Rappel__: Prenez l'habitude de sauver votre code régulièrement (```Ctrl+Shift+S```)

### Liens

- [Create Hello World](https://code.visualstudio.com/docs/cpp/config-mingw#_create-hello-world)

- [Explore ```IntelliSense```](https://code.visualstudio.com/docs/cpp/config-mingw#_explore-intellisense)

## Étape 3 - Compilation du code

Le fichier ```tasks.json``` a pour but de dire à VSC comment il doit compiler votre code et sera généré automatiquement. Voici la marche à suivre:

![18_compile](https://i.imgur.com/DVjHdps.png)

![19_compile](https://i.imgur.com/Rqf7DHM.png)

![20_compile](https://i.imgur.com/H0zptm1.png)

Ensuite, il vous faudra revenir sur l'onglet ```helloWorld.cpp``` pour que le focus se fasse sur le fichier à compiler. Pour ça, il vous suffit d'utiliser le raccourcis ```Ctrl+Shift+B``` et la commande se lancera automatiquement:

![21_compile](https://i.imgur.com/NKEHCz8.png)

Comme vous pouvez le voir, un fichier ```helloWorld.exe``` a été généré dans l'explorateur de fichier à gauche. Si on click sur le fichier, un message s'affiche pour nous demander si on veut afficher son contenu dans l'éditeur. 

![22_binary_file](https://i.imgur.com/eRbaVQE.png)

Si on choisit de  clicker sur __```Do you want to open it anyway?```__, le résultat obtenu est le suivant:

![23_binary_files](https://i.imgur.com/crLK551.png)

Maintenant que le fichier ```helloWorld.exe``` a été généré, vous pouvez ouvrir le terminal intégré à VSC et lancer le programme, soit en passant par la barre d'outils, soit en utilisant le raccourcis ```Ctrl+Shift+"``` (touche comprenant _" ! ]_).

![24_terminal](https://i.imgur.com/o88BsRo.png)

Pour lancer le programme, allez dans le dossier comprenant ```helloWorld.exe``` et lancez la commande ```.\helloWorld.exe```

![25_terminal](https://i.imgur.com/Vpfglek.png)

Voilà, vous avez lancé votre premier programme avec Visual Studio Code :tada: !

```json

//tasks.json

{
	"version": "2.0.0",
	"tasks": [
	  {
		"type": "shell",
		"label": "C/C++: g++.exe build active file",
		"command": "C:\\Program Files\\mingw-w64\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\g++.exe",
		"args": [
			"-Wall",
			"-g",
			"${fileDirname}\\*.cpp",
			"-o",
			"${fileDirname}\\${fileBasenameNoExtension}.exe",
			"-std=c++17"
		],
		"options": {
		  "cwd": "${workspaceFolder}"
		},
		"problemMatcher": ["$gcc"],
		"group": {
		  "kind": "build",
		  "isDefault": true
		},
                "detail": "compilateur : \"C:\\Program Files\\mingw-w64\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\g++.exe\""
	  }
	]
  }

```

### Liens

- [Build helloWorld.cpp](https://code.visualstudio.com/docs/cpp/config-mingw#_build-helloworldcpp)

- [Running the Build](https://code.visualstudio.com/docs/cpp/config-mingw#_running-the-build)

- [Modifying ```tasks.json```](https://code.visualstudio.com/docs/cpp/config-mingw#_modifying-tasksjson)

## Étape 4 - Le debug

Avant de pouvoir débuguer, il va falloir générer un fichier supplémentaire dans le dossier ```.vscode```, ```launch.json```. Pour ce faire, vous pouvez passez par ```Run``` dans la barre d'outils, puis sélectionner ```Add Configuration```, ou utiliser le raccourcis ```F5``` qui vous amènera directement au bon endroit:

![27_gdb](https://i.imgur.com/GwVahmg.png)

Sélectionnez ```C++ (GDB/LLDB)```:

![26_gdb](https://i.imgur.com/nWqDxEp.png)

Puis ```g++.exe ...```:

![28_gdb](https://i.imgur.com/u2Vbl0m.png)

Ça entrainera la création du fichier ```launch.json```, et des choses se passeront dans votre terminal:

![30_gdb](https://i.imgur.com/XuziO6X.png)

```json

//launch.json

{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "g++.exe - Générer et déboguer le fichier actif",
            "type": "cppdbg",
            "request": "launch",
            "program": "${fileDirname}\\${fileBasenameNoExtension}.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            //"console": "externalTerminal",
            "MIMode": "gdb",
            "miDebuggerPath": "C:\\Program Files\\mingw-w64\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\gdb.exe",
            "setupCommands": [
                {
                    "description": "Activer l'impression en mode Pretty pour gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "C/C++: g++.exe générer le fichier actif"
        }
    ]
}

```

__Pour plus d'information sur le debug__, vous pourrez faire un tour dans la doc officielle [ici](https://code.visualstudio.com/docs/cpp/config-mingw#_start-a-debugging-session)

### Liens

- [Debug helloWorld.cpp](https://code.visualstudio.com/docs/cpp/config-mingw#_debug-helloworldcpp)
- [Start a debugging session](https://code.visualstudio.com/docs/cpp/config-mingw#_start-a-debugging-session)
- [Set a Watch](https://code.visualstudio.com/docs/cpp/config-mingw#_set-a-watch)

## Étape 5 - Configuration des propriétés
Utile notamment pour configurer la version de C et C++ à utiliser dans vos programme, vous pouvez générer un fichier ```c_cpp_properties.cpp``` dans le dossier ```.vscode```. Tout d'abord, vous devrez appeler la _palette de commande_ soit en passant par la barre d'outils, soit en utilisant le raccourcis ```Ctrl+Shift+P```:

![31_command_palette](https://i.imgur.com/TadnFmJ.png)

Puis choisissez ```C/C++: Edit Configurations (UI)```:

![32_command_palette](https://i.imgur.com/um7EzXV.png)

Vous pourrez ensuite configurer les propriétés de C/C++ via l'onglet qui se sera affiché:

![33_cpp_properties](https://i.imgur.com/tCOvNEM.png)

![34_cpp_properties](https://i.imgur.com/MuZonTo.png)

![35_cpp_properties](https://i.imgur.com/gpbXN4s.png)

![36_cpp_properties](https://i.imgur.com/VDi5fYf.png)

Vous pourrez laisser les autres champs tel-quel.

```json
//c_cpp_properties.json

{
    "configurations": [
        {
            "name": "GCC",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE"
            ],
            "windowsSdkVersion": "10.0.17763.0",
            "compilerPath": "C:/Program Files/mingw-w64/x86_64-8.1.0-posix-seh-rt_v6-rev0/mingw64/bin/g++.exe",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-x64"
        }
    ],
    "version": 4
}
```

### Liens

-[C/C++ Configuration](https://code.visualstudio.com/docs/cpp/config-mingw#_cc-configurations)
