# Utilisation git

## Branches

### Vérifier l'état de sa branche
`git status`

### Créer une nouvelle branche
`git branch <NOM_DE_BRANCHE`

### Changer de branches
`git checkout <NOM_DE_BRANCHE>`

## Versionner du code
1. Vérifiez que vous êtes bien à **la racine du projet**, car le versionning ne se fera qu'à partir de là
2. Vérifiez que vous êtes sur la bonne branche et que vous disposez de la dernière version via la commande `git status`
Normalement, les fichiers que vous avez modifié sur votre branche locale et qui n'ont pas encore été versionnés apparaissent en rouge, contrôlez les rapidement.
3. Ajouter les fichiers modifiés à votre prochain commit via la commande `git add .`
4. Refaite un `git status` pour vous assurez que tous les fichiers qui étaient en rouge sont désormais en vert
5. Si tout est ok, vous pouvez commiter vos modifications sur votre branche via la commande `git commit -m "<VOTRE_MESSAGE_DE_COMMIT>"`
/!\ Il faut absolument mettre un message concis est clair qui explique vos modifications
6. Une fois que vous voulez mettre en ligne un ou plusieurs de vos commits, utilisez la commande `git push`

Votre code a été versionné sur le projet en ligne.


