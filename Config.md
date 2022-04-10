## Text editor
De text editor die ik gebruik is visual studio code(vscode). Ik gebruik vscode vanwege de support voor veel talen, syntax highlighting, custom themes, veel plugins en een tal van andere features. Vscode is de text editor die ik altijd al heb gebruikt en tot dusver heb ik geen reden gehad om te switchen.

## Command line
Ik gebruik de Windows subsystem for Linux(wsl) command line om bijvoorbeeld te pushen naar git. Wsl is een Windows feature waarmee je een Linux file-systeem kan gebruiken. Via de wsl cli open je bijvoorbeeld je code in vscode of push je naar je git repo.

### Linux commands (ubuntu)
Een aantal commands die belangrijk zijn om de linux command line te gebruiken:
| Command | Uitleg | Voorbeeld |
|---|---|---|
| `ls` | list, toont een lijst met alle bestanden en directories in de huidige folder | `ls` |
| `cd` | change directory, verander huidige folder | `cd ../foo` |
| `pwd`  | print working directory, laat de path zien van de huidige folder | `pwd` |
| `rm` | remove, verwijder bestanden | `rm bar.txt` |
| `rmdir`  | remove directory, verwijder directories | `rmdir baz` |
| `touch`  | maakt een bestand aan | `touch bar.txt` |
| `sudo`  | superuser do, voert command uit met systeemrechten | `sudo apt-get update` |
| `install`  | Installeer een package/programma | `sudo apt install curl` |
| `clear`  | maak de terminal leeg | `clear` |

### Git commands
Nu we de basis weten van de Linux commands, is het handig om wat Git commands te leren. Git commands gebruik je bijvoorbeeld om code uit repositories te pushen of pullen.
N.B.: Al deze commands hebben vooraafgaand het woord `git`. `clone` wordt dus `git clone`.
| Command | Uitleg | Voorbeeld |
|---|---|---|
| `clone` | Clone een github repo naar je computer | `git clone https://github.com/ArisRosbach/blokTech.wiki.git` |
| `pull` | Haal het werk op uit een repo en update je lokale werk | `git pull https://github.com/ArisRosbach/blokTech.wiki.git` |
| `commit` | Sla bestanden op in lokale repo | `git commit -m "bugfix"` |
| `push` | Sla bestanden op in online repo | `git push origin branchName` |
| `checkout` | Verander van branch | `git checkout -b branchName` |
| `status` | Toont huidige repo en file changes | `git status` |

### Resources
* https://code.visualstudio.com/docs/editor/whyvscode#:~:text=With%20support%20for%20hundreds%20of,navigate%20your%20code%20with%20ease.
<br>
* https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux
* https://docs.microsoft.com/en-us/windows/wsl/faq 
* https://www.tutorialworks.com/linux-commands/ 