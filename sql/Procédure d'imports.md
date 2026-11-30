# Import des données — URBANWATT

Cette procédure décrit l'import des jeux de données dans PostgreSQL à l'aide de pgAdmin.

## 1. Préparer l'environnement

1. Renseigner les paramètres PostgreSQL dans `infra/.env`.
2. Dans `infra/compose.yaml`, remplacer `/home/<user>/data_db` par le chemin réel du dossier contenant les fichiers à importer.
3. Démarrer les services depuis la racine du projet :

```bash
docker compose -f infra/compose.yaml up -d
```

Le dossier hôte est monté dans les conteneurs sous `/imports`. Les fichiers doivent être accessibles depuis pgAdmin.

## 2. Créer le schéma

Dans pgAdmin, se connecter à la base configurée dans `infra/.env`, ouvrir **Query Tool**, puis exécuter :

```sql
-- Exécuter le contenu de sql/01_schema.sql
```

Ce script crée les neuf tables et leurs relations.

## 3. Importer les fichiers

Pour chaque table :

1. Ouvrir **Schemas → public → Tables**.
2. Clic droit sur la table cible, puis **Import/Export Data**.
3. Choisir **Import** et sélectionner le fichier correspondant dans `/imports`.
4. Sélectionner le format CSV.
5. Vérifier l'en-tête, le séparateur, l'encodage et la correspondance des colonnes.
6. Lancer l'import.

Respecter l'ordre des dépendances :

`stations` → `clients` et `techniciens` → `bornes` → `vehicules` → `sessions_recharge` → `paiements` et `incidents` → `interventions`.

## 4. Vérifier l'import

Exécuter le script `sql/02_verifications.sql` dans pgAdmin.

Il contrôle :
- Le nombre de lignes par table.
- Les références orphelines.
- La répartition des statuts des sessions.

Les contrôles d'orphelins doivent retourner **0**.

Volumes de référence documentés :
- 120 stations
- 600 bornes
- 15 000 clients
- 18 000 véhicules
- 250 000 sessions de recharge
- 217 300 paiements

## Points d'attention

- Une erreur de clé étrangère indique souvent une table parente manquante ou un identifiant absent.
- Une erreur de conversion peut venir d'une date, d'un nombre ou d'un séparateur CSV incorrect.
- En cas de doublon, vérifier les clés primaires et les colonnes uniques.
- Ne pas versionner les données sensibles ni `infra/.env`.