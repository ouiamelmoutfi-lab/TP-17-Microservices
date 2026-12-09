# TP 17 : Comparer JSON, XML et Protobuf avec Node.js

## 1. Installation et exécution

Depuis le dossier `json-xml-protobuf-lab`, installer les dépendances `xml-js` et `protobufjs`, puis lancer le script.

```powershell
npm install
node index.js
```

## 2. Données de départ

Le TP utilise trois employés. Chaque enregistrement contient un identifiant, un nom et un salaire.

<img width="669" height="338" alt="Screenshot 2026-12-09 093942" src="https://github.com/user-attachments/assets/bfbc61dd-90a3-4b4f-9b03-b64f65a9ec56" />

## 3. Taille des fichiers

Le script sérialise la liste et écrit trois fichiers. Protobuf produit le fichier le plus compact pour ces données.

<img width="652" height="295" alt="Screenshot 2026-12-09 100123" src="https://github.com/user-attachments/assets/07704a2f-9f5a-41f6-a629-9c2670b96fb2" />

## 4. Encodage et décodage

La dernière exécution affiche les six mesures de temps et les résultats du décodage des trois formats. Sur cet essai, JSON a été le plus rapide à encoder et à décoder. Les temps varient d’une exécution à l’autre

<img width="1358" height="671" alt="Screenshot 2026-12-09 100531" src="https://github.com/user-attachments/assets/3121e148-1d9d-4e89-9ef9-7964d614711c" />
