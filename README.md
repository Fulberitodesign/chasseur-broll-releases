# Chasseur de B-roll · installeurs

Logiciel pour monteurs vidéo : tu colles un script, une phrase ou un mot, et Chasseur de B-roll
te propose des B-roll à insérer dans ta vidéo :

- **Mise en scène** : une scène imaginée pour chaque passage, l'image générée dans ton style, puis animée en vidéo.
- **Vidéo** : des plans filmés à chercher sur Pexels, Pixabay, Mixkit ou Storyblocks, avec les recherches prêtes.
- **Photo** : des photos à animer au montage, à chercher sur Unsplash, Pexels, Pixabay ou Freepik.

Ce dépôt contient uniquement les installeurs (le code de l'outil est privé).

## Télécharger

👉 **[Dernière version](https://github.com/Fulberitodesign/chasseur-broll-releases/releases/latest)**

- Windows : [`Chasseur-de-B-roll-Setup.exe`](https://github.com/Fulberitodesign/chasseur-broll-releases/releases/latest/download/Chasseur-de-B-roll-Setup.exe)
- Mac : [`Chasseur-de-B-roll-Setup.dmg`](https://github.com/Fulberitodesign/chasseur-broll-releases/releases/latest/download/Chasseur-de-B-roll-Setup.dmg)

Pas besoin de compte GitHub pour télécharger.

## Installer

1. Télécharge l'installeur et lance-le. Une icône **Chasseur de B-roll** apparaît sur le Bureau.
2. L'appli n'est pas signée, c'est normal :
   - **Windows** : si « Windows a protégé votre ordinateur » s'affiche, clique
     **Informations complémentaires** puis **Exécuter quand même**.
   - **Mac** : fais un clic droit sur Chasseur de B-roll dans Applications → **Ouvrir** → **Ouvrir**.
     Si le Mac dit que l'appli est « endommagée », ouvre le Terminal et tape :
     `xattr -cr "/Applications/Chasseur de B-roll.app"` puis relance l'appli.

## Premier lancement : 3 clés gratuites

Ouvre **Réglages** et colle tes clés. Aucune ne demande de carte bancaire.

| Clé | À quoi elle sert | Où la créer |
|---|---|---|
| **Google Gemini** | écrire les idées de B-roll | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| **Pollinations** | générer les images (sans filigrane, plus rapide) | [enter.pollinations.ai](https://enter.pollinations.ai) |
| **Agnes AI** | garder les mêmes personnages, reproduire une image, et animation de secours | [agnes-ai.com](https://agnes-ai.com) |

Dans **Moteur d'images**, garde **Gratuit (Pollinations)**. Dans **Animation vidéo**, garde
**Rapide (Hugging Face)** : gratuit, sans clé, environ 1 minute par vidéo.

- Hugging Face limite le nombre de vidéos gratuites par jour. Si la limite est atteinte, l'appli passe
  toute seule à Agnes AI. Pour en avoir davantage, tu peux coller une clé Hugging Face gratuite
  (facultative) créée sur [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
- Les options Google payantes (Nano Banana) ne sont pas nécessaires : laisse-les de côté.
- La file gratuite d'Agnes est parfois lente : une animation peut prendre plusieurs minutes.
- Si la clé Pollinations n'a plus de crédits, l'appli continue sans clé (petit filigrane possible).
- **Wan2GP** (animation sur ton PC) est expérimental : il demande une carte graphique NVIDIA et
  l'installation de [Wan2GP](https://github.com/deepbeepmeep/Wan2GP). Réservé aux curieux.

## Où sont mes fichiers ?

- Images et vidéos générées : `Documents\Chasseur de B-roll\`, un dossier par projet.
- Tes clés restent sur ton ordinateur. Elles ne sont envoyées qu'au service concerné.
