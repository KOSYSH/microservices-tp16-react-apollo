# TP16 – Projet React avec GraphQL et Apollo Client

## 1. Installation et lancement

Le sujet demande Node.js 16 ou supérieur et npm. Les dépendances verrouillées de cette version nécessitent Node.js 18 ou supérieur. Les tests ont été réalisés avec Node.js 24. Le projet `gestion-comptes` utilise React, React Scripts, Apollo Client 3, GraphQL et Tailwind CSS 3.

Lancer le service GraphQL depuis le dossier [banque-service](banque-service) avec un JDK compatible avec ce service.

```bash
bash mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8083 --server.address=127.0.0.1"
```

Depuis le dossier du TP16, lancer le client React.

```bash
npm ci
npm start
```

Ouvrir l’[application](http://localhost:3000). Le proxy de développement transmet les requêtes Apollo de `/graphql` au service local sur le port 8083.

## 2. Tests dans l’application

### Création d’un compte

![Compte courant créé depuis le formulaire React](captures/01-creation-compte.png)

Nous créons un compte courant avec un solde initial de 1 500 €. La mutation `saveCompte` renvoie son identifiant et Apollo recharge la liste des comptes.

### Liste et détails des comptes

![Liste des comptes et détails du compte courant](captures/02-liste-et-details.png)

Nous créons aussi un compte épargne de 650,50 €. La requête `allComptes` affiche les deux comptes. Un clic sur l’identifiant du compte courant charge ses détails avec `compteById`.

### Dépôt

![Dépôt de 500 euros et solde de 2 000 euros](captures/03-depot.png)

Nous enregistrons un dépôt de 500 € sur le compte courant avec `addTransaction`. Le solde passe à 2 000 € et le dépôt apparaît dans l’historique.

### Retrait et historique

![Retrait de 120 euros et historique du compte courant](captures/04-retrait-et-historique.png)

Nous enregistrons un retrait de 120 €. Le solde passe à 1 880 €. Le filtre de l’historique permet de consulter les opérations d’un compte avec `compteTransactions` ou celles de tous les comptes avec `allTransactions`.

### Filtrer et supprimer un compte

![Filtre Épargne vérifié dans le client React](captures/05-filtre-par-type.png)

Le filtre Épargne interroge `findCompteByType` et affiche le compte créé pour la vérification.

![Liste filtrée après suppression du compte d’essai](captures/06-suppression-compte.png)

La mutation `deleteCompte` supprime le compte d’essai. Le service conserve les comptes qui possèdent un historique de transactions.

## 3. Compatibilité avec le service du TP15

Le sujet nomme l’argument de `addTransaction` `transactionRequest`. Le service existant attend `transaction`. Le client conserve la variable `$transactionRequest` et la transmet à l’argument `transaction`.

Le dossier `banque-service` contient la version de l’API utilisée pour les captures, notamment la mutation `deleteCompte`. Les formulaires utilisent les champs d’entrée du sujet, qui ne demandent pas de date.
