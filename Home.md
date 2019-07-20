![https://i.imgur.com/jihvq3E.png](https://i.imgur.com/jihvq3E.png "Logo")


# Bienvenue sur le wiki de MinecraftDiscordRichPresence!

(English wiki here ➡️ )
## **Installation:**
**Avant tout, assurez vous d'avoir créer une application sur le [panel développeur de Discord](https://discordapp.com/developers/applications/).**

- Télécharger le mod [ici](https://github.com/M4TH1EU/MinecraftDiscordRichPresence/releases).
- Ajouter le mod à votre jeu (dans le dossier mods/)
- Lancer le jeu afin de créer le fichier de configuration.

## **Configuration:**

**/!\ Prérequis : [Installation](#installation)⬆️ /!\\**
- Rendez vous dans le dossier de votre jeu (exemple: .minecraft)
- Rendez-vous dans le dossier config/ et ouvrez le fichier ``richpresence.json`` avec un éditeur de texte. *(évitez le bloc-notes de windows...)*
- Dans ce fichier vous aller retrouver plusieurs paramètres et voici plus d'infos sur ces derniers.

Fichier de config :
```json
{
  "_comment": "Variables disponibles :",
  "_comment2": "%player-name% - Nom du joueur.",
  "_comment3": "%server-connected-player% - Nombre de joueur connecté au serveur.",
  "_comment4": "%server-max-slot% - Nombre de slots du serveur",
  "server-ip": "mc.hypixel.net",
  "server-port": "25565",
  "application-settings": {
    "applicationID": "601875975533232158",
    "large-image-name": "discord_logo",
    "large-image-text": "En train de tester ce mod !"
  },
  "advanced-status-custom": {
    "onJoinServer": {
      "enable": true,
      "message": "En jeu."
    },
    "onQuitServer": {
      "enable": true,
      "message": "Dans le menu principal."
    },
    "inPauseMenu": {
      "enable": true,
      "message": "Dans le menu pause."
    },
    "inMainMenu": {
      "enable": true,
      "message": "Dans le menu principal."
    },
    "inInventory": {
      "enable": false,
      "message": "Dans l'inventaire."
    }
  }
}
```

Prennons le bout par bout : 
```json
"server-ip": "mc.hypixel.net",
"server-port": "25565",
```
Ici vous pouvez définir l'adresse IP et le port de votre serveur si vous souhaitez utiliser les variables ``%server-connected-player%`` et/ou ``%server-max-slot%``.

```json
"application-settings": {
    "applicationID": "601875975533232158",
    "large-image-name": "discord_logo",
    "large-image-text": "En train de tester ce mod !"
  },
```
Cette partie est très importante, c'est celle qui va indiquer au mod quelle application afficher sur votre profile. 
- ``applicationID`` correspond au "Client ID" que vous pouvez retrouvez sur la page principale de votre application sur le panel développeur de Discord.
- ``large-image-name`` correspond au nom que vous avez donné [à l'image que vous voulez afficher en gros sur votre profile](https://imgur.com/G9pWLLa) dans le menu [Rich Presence -> Art Assets](https://i.imgur.com/MtjQL9u.png) de votre application Discord.
- ``large-image-text`` correspond au texte que vous voulez afficher sur votre profile [quand vous passez votre souris sur l'image](https://i.imgur.com/KnGFdpX.

```json
"advanced-status-custom": {
    "onJoinServer": {
      "enable": true,
      "message": "En jeu."
    },
    "onQuitServer": {
      "enable": true,
      "message": "Dans le menu principal."
    },
    "inPauseMenu": {
      "enable": true,
      "message": "Dans le menu pause."
    },
    "inMainMenu": {
      "enable": true,
      "message": "Dans le menu principal."
    },
    "inInventory": {
      "enable": false,
      "message": "Dans l'inventaire."
    }
  }
```

Cette partie va servir à afficher des informations complémentaires sur votre profile Discord. Comme [ça](https://i.imgur.com/xHJeZ39.png) par exemple.
On retrouve plusieurs "blocs":
- ``onJoinServer`` : Quand le joueur rejoint un serveur.
- ``onQuitServer`` : Quand le joueur quitte un serveur. (Risque d'être supprimé car même utilité que ``inMainMenu``).
- ``inPauseMenu`` : Quand le joueur ouvre le menu pause (ESC).
- ``inMainMenu`` : Quand le joueur est dans le menu principal (Lancement du jeu)
- ``inInventory`` : Quand le joueur ouvre son inventaire.

Vous pourrez voir un variable ``enable`` dans chaque "bloc", cette dernière sert à activer ou nous le "bloc" en question.

Si vous avez un soucis venez me voir sur Discord -> ``M4TH1EU#0001``

</details>
