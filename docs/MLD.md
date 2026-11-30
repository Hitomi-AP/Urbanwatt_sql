
# Modèle Logique de Données

**STATION**

`id_station` **PK**, code_station, nom_station, ville, adresse, date_ouverture

**BORNE**

`id_borne` **PK**, `id_station` **FK**, code_borne, puissance_kw, connecteur, etat

**CLIENT**

`id_client` **PK**, prenom, nom, email, ville, date_inscription

**VEHICULE**

`id_vehicule` **PK**, `id_client` **FK**, immatriculation, marque, modele, capacite_batterie_kwh

 **SESSION**  **_** **RECHARGE**

`id_session` **PK**, `id_borne` **FK**, `id_vehicule` **FK**, debut_session, fin_session, energie_kwh, cout_eur, statut

**PAIEMENT**

`id_paiement` **PK**, `id_session` **FK**, date_paiement, montant_eur, mode_paiement, statut

**INCIDENT**

`id_incident` **PK**, `id_borne` **FK**, date_signalement, date_resolution, categorie, gravite, statut, description

**TECHNICIEN**

`id_technicien` **PK**, prenom, nom, email

**INTERVENTION**

`id_intervention` **PK**, `id_incident` **FK**, `id_technicien` **FK**, date_debut, date_fin, statut, compte_rendu
