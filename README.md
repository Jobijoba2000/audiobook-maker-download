# Audiobook Maker

Audiobook Maker est une application Windows qui transforme vos livres EPUB en livres audio grâce à des modèles de synthèse vocale exécutés sur votre ordinateur.

## Télécharger et lancer

1. Dans la section **Releases** de ce dépôt, téléchargez le fichier ZIP dont le nom se termine par `_win64.zip`.
2. Décompressez l’archive dans un dossier accessible en écriture, avec un chemin court, par exemple `C:\Audio\audiobook-maker`.
3. Ouvrez `audiobook-maker.exe`. Au premier lancement, une fenêtre console télécharge et vérifie les modèles, Ollama et les bibliothèques PyTorch CUDA. L’interface s’ouvre ensuite.
4. Ajoutez vos fichiers EPUB et lancez la conversion. Les livres audio sont enregistrés dans le dossier `output`.

## Configuration requise

- Windows 10 ou 11 en 64 bits.
- Carte NVIDIA GeForce RTX série 30, 40 ou 50 avec un pilote à jour.
- Une connexion Internet et plusieurs gigaoctets d’espace libre pour l’installation initiale.

Après l’installation, la conversion peut fonctionner hors ligne. Un EPUB de démonstration et la voix française Claire sont fournis.
