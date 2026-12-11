# Audiobook Maker

Audiobook Maker est une application Windows qui transforme vos livres EPUB en livres audio grâce à des modèles de synthèse vocale exécutés sur votre ordinateur.

## Télécharger et lancer

1. Dans la section **Releases** de ce dépôt, téléchargez le fichier ZIP dont le nom se termine par `_win64.zip`.
2. Décompressez l’archive dans un dossier accessible en écriture, avec un chemin court, par exemple `C:\Audio\audiobook-maker`.
3. Ouvrez `audiobook-maker.exe`. Au premier lancement, une fenêtre console télécharge et vérifie les modèles, Ollama et les bibliothèques PyTorch CUDA. L’interface s’ouvre ensuite.
4. Ajoutez vos fichiers EPUB et lancez la conversion. Les livres audio sont enregistrés dans le dossier `output`.

## Modèles utilisés

- **Qwen3-TTS 12Hz 0.6B Base** et **Qwen3-TTS 12Hz 1.7B Base** pour la synthèse vocale à partir d’une voix de référence.
- **Qwen3.5 4B**, exécuté avec Ollama, pour le découpage intelligent des chapitres. Cette option est désactivée par défaut.

## Configuration requise

- Windows 10 ou 11 en 64 bits.
- Carte NVIDIA GeForce RTX série 30, 40 ou 50 avec **au moins 8 Go de VRAM** et un pilote à jour.
- Connexion Internet et **25 Go d’espace disque libre conseillés** pour la première installation. Le dossier installé occupe environ **20 Go** avec les modèles, PyTorch CUDA et Ollama.

## Configuration testée

Audiobook Maker a été testé sous Windows 11 avec un Intel Core i5-14500 et une NVIDIA GeForce RTX 4060 de 8 Go. Les profils de configuration fournis ont été réglés sur cette carte avec 8 Go de VRAM.

Sur cette configuration, la synthèse génère environ 10 à 40 minutes d’audio par minute de calcul (x10 à x40 le temps réel), selon le modèle et les options choisis. Une configuration plus puissante peut offrir un débit supérieur.

Après l’installation, la conversion peut fonctionner hors ligne. Un EPUB de démonstration et la voix française Claire sont fournis.
