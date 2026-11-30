# Bulles Duo

Petit jeu de bulles inspiré de Zuma, jouable à deux en ligne. L'hôte crée une partie, partage le lien (notamment par WhatsApp) et le second joueur rejoint depuis son téléphone ou son ordinateur.

## Mise en ligne avec GitHub Pages

1. Dans le dépôt GitHub, ouvre **Settings → Pages**.
2. Dans **Build and deployment**, sélectionne **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`.
3. Enregistre et attends la publication. Le jeu sera disponible à l'adresse Pages affichée par GitHub.
4. Ouvre cette adresse, clique sur **Créer une partie**, puis partage l'invitation WhatsApp.

Le dépôt doit rester public pour utiliser GitHub Pages gratuitement sur un compte GitHub Free.

## Jouer

- L'hôte ouvre le site et clique sur **Créer une partie**.
- Il envoie le lien généré à son ami avec **WhatsApp** ou **Copier**.
- L'invité ouvre le lien : la connexion à la salle démarre automatiquement.
- Gardez les deux pages ouvertes pendant la partie. Visez avec la souris ou le doigt et cliquez/touchez pour tirer. La barre d'espace permet aussi de tirer.

La connexion entre joueurs utilise PeerJS et son service public de signalisation WebRTC. Une connexion Internet est nécessaire. Le navigateur demande une connexion sécurisée (HTTPS), fournie par GitHub Pages.
