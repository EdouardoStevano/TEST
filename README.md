# 💶 MesFinances — Gestion d'argent personnelle

Application web **100 % autonome** (un seul fichier `index.html`, aucune installation,
aucun serveur) pour gérer votre argent au quotidien.

## 🚀 Lancer l'application

Double-cliquez simplement sur **`index.html`** (ou ouvrez-le dans Chrome, Edge, Firefox ou Safari).

> Astuce : au premier lancement, cliquez sur **« Charger la démonstration »** pour
> explorer l'application avec 6 mois de données réalistes.

## ✨ Fonctionnalités

| Onglet | Ce que vous pouvez faire |
|---|---|
| 📊 **Tableau de bord** | Solde total, revenus/dépenses du mois, épargne, évolution du solde sur 6 mois, répartition par catégorie, alertes de budget, dernières opérations |
| 🧾 **Transactions** | Ajouter / modifier / supprimer vos achats, revenus et virements ; recherche et filtres (mois, catégorie, compte, type) ; historique global groupé par jour |
| 📅 **Calendrier** | Vue mensuelle de vos dépenses jour par jour (intensité colorée), clic sur un jour pour le détail ou pour ajouter une opération |
| 📈 **Statistiques** | Dépenses par catégorie avec comparaison au mois précédent, historique sur 12 mois, moyenne par jour, taux d'épargne, top 5 des dépenses |
| 🎯 **Budgets & seuils** | Seuil global mensuel + seuil par catégorie, jauges de progression, alertes à 80 % et au dépassement (aussi en direct quand vous ajoutez un achat) |
| 🔮 **Prévisions** | Projection de votre solde sur 3 à 36 mois à partir de vos moyennes ; simulation « et si » (réduire les dépenses de X %, revenu supplémentaire) ; calculateur d'objectif (combien épargner par mois pour atteindre un montant à une date) |
| 🐷 **Épargne** | Objectifs d'épargne avec progression et versements ; conseils personnalisés générés depuis vos données (règle 50/30/20, poste n°1, hausses inhabituelles…) ; détection automatique des abonnements récurrents et de leur coût annuel |
| 🏦 **Comptes & données** | Plusieurs comptes (courant, livret, espèces…), virements entre comptes, **import de relevés bancaires CSV** avec catégorisation automatique, export/restauration JSON, export CSV |

## 🏦 « Lier mes comptes bancaires » — comment ça marche ?

- **Aujourd'hui** : exportez le relevé **CSV** depuis l'espace client de votre banque
  (toutes les banques françaises le proposent) et importez-le dans l'onglet
  *Comptes & données*. Le séparateur (`;` ou `,`), les dates (`JJ/MM/AAAA` ou
  `AAAA-MM-JJ`) et les montants français (`-12,34`) sont détectés automatiquement,
  et les catégories sont devinées d'après le libellé (Carrefour → Alimentation,
  Netflix → Abonnements, etc.).
- **Connexion automatique (DSP2)** : une synchronisation bancaire en temps réel
  nécessite un agrégateur agréé (Bridge, Powens, Tink, GoCardless…) et un serveur
  avec des clés d'API. C'est une évolution possible du projet, mais elle ne peut
  pas fonctionner dans un simple fichier HTML.

## 🔒 Vos données

Tout est stocké **dans votre navigateur** (`localStorage`) — rien n'est envoyé sur
internet. Pensez à faire un **export JSON** régulier (bouton dans *Comptes &
données*) pour sauvegarder, et à le restaurer si vous changez de navigateur.

## 🛠️ Technique

- HTML / CSS / JavaScript pur, aucune dépendance, aucun build.
- Graphiques SVG faits main (courbes, barres, anneau, calendrier de chaleur) avec
  infobulles au survol.
- Thème clair / sombre automatique selon les préférences du système.
- Interface adaptée mobile (navigation en bas d'écran).
