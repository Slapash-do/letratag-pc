# Éditeur LetraTag 200B pour PC

🇫🇷 Français · [🇬🇧 English](README.en.md)

Une page web toute simple pour **créer et imprimer des étiquettes sur une DYMO LetraTag 200B depuis un PC**, en Bluetooth, sans passer par l'appli mobile.

<p align="center">
  <img src="capture.png" alt="L'éditeur en français" width="49%">
  <img src="capture-en.png" alt="L'éditeur en anglais" width="49%">
</p>
<p align="center"><i>En français ou en anglais, au choix (bouton 🌐)</i></p>

> ⚠️ Projet perso, fait pour mes propres besoins (avec l'aide de l'IA Claude). Il n'est **ni officiel ni soutenu par DYMO**. Il marche chez moi, mais sans garantie : une mise à jour de l'étiqueteuse pourrait le casser.

## ✨ Ce qu'il fait

- ✏️ Une étiquette par ligne, deux lignes sur la même étiquette avec `|` (ex. `Bureau | Tiroir 2`)
- 🔢 Quantité de 1 à 100 (boutons rapides 10 / 20 / 30 / 40), imprimées à la suite sur une bande avec un trait de coupe
- 🔤 Choix de la police (polices installées sur le PC), gras, italique, souligné, texte inversé, espacement des lettres
- ⭐ Petit symbole décoratif (étoile, cœur, ballon…), cadre, date du jour
- 📏 Longueur fixe (ex. 30 mm), marges avant et après réglables
- 👀 Aperçu de chaque étiquette avant impression
- 💾 « Mes étiquettes » : enregistrer ses étiquettes avec leur mise en forme, les réimprimer en un clic, export et import dans un fichier
- 🎨 Bouton « Style appli Dymo » qui imite le rendu de l'appli officielle
- 🌐 Interface en français ou en anglais (bouton 🌐, langue du navigateur par défaut)

## 🧰 Ce qu'il faut

- Une **DYMO LetraTag 200B** (le modèle Bluetooth). Les autres étiqueteuses ne sont pas compatibles.
- Un **PC avec Bluetooth** (intégré ou clé USB)
- **Google Chrome** ou **Microsoft Edge**. Firefox ne gère pas le Bluetooth web.

## 🚀 Utilisation

1. Ouvre la page en ligne (lien GitHub Pages en haut à droite de ce dépôt, rubrique « About »), ou télécharge [`letratag-pc.zip`](https://github.com/Slapash-do/letratag-pc/releases/latest/download/letratag-pc.zip), décompresse-le et ouvre `index.html` dans Chrome ou Edge.
2. Allume l'étiqueteuse et **ferme l'appli LetraTag Connect** sur ton téléphone (une seule connexion à la fois).
3. Clique sur **Connecter l'étiqueteuse** et choisis « Letratag… » dans la liste.
4. Tape tes étiquettes, vérifie l'aperçu, clique sur **Imprimer**.

Rien n'est installé : tout se passe dans ton navigateur, et tes étiquettes enregistrées restent dans ce navigateur. **Le texte de tes étiquettes n'est jamais envoyé sur Internet.**

📊 La page en ligne compte, de façon anonyme, le nombre de visites et d'impressions avec [GoatCounter](https://www.goatcounter.com) (sans cookies, sans données personnelles, juste un chiffre). La version téléchargée, ouverte depuis ton PC, ne compte rien.

## 🛠️ Si ça ne marche pas

- Rien ne sort, texte coupé ou à l'envers : ouvre **Réglages avancés** (Retourner haut/bas, Miroir, taille des paquets).
- Les séries ne sortent pas : choisis « Une impression par copie » à la ligne « Copies » de la mise en forme.
- Le journal en bas de l'aperçu indique ce que répond l'étiqueteuse.

## 🤖 Pour une autre étiqueteuse Bluetooth

Ce code ne parle que le « langage » de la LetraTag 200B. Pour un autre modèle, il faut connaître son propre protocole Bluetooth. Tu peux donner ce code à une IA comme base, mais sans ce protocole, ça ne marchera pas.

## 🙏 Crédits

- Le protocole Bluetooth de la LT-200B vient du travail du projet open source [thermal-label/letratag](https://github.com/thermal-label/letratag) (licence MIT). Merci à eux !
- Page écrite avec l'aide de Claude (Anthropic).
- DYMO et LetraTag sont des marques de leurs propriétaires. Ce projet n'a aucun lien avec eux.

## 🔢 Versions

Voir [CHANGELOG.md](CHANGELOG.md).

## 📄 Licence

MIT : tu peux l'utiliser, le modifier et le partager librement. Voir [LICENSE](LICENSE).
