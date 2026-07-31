# Configuration Google Sheets — Node "Save To Google Sheet"

Ce document explique, étape par étape, comment configurer Google Cloud, Google Sheets et le node n8n `Save To Google Sheet` (Google Sheets → Append Row) utilisé dans le workflow **Automation of Odoo Task Entry via a Telegram Voice Agent**.

## Sommaire

1. [Créer le Google Sheet](#1-créer-le-google-sheet)
2. [Créer le projet Google Cloud](#2-créer-le-projet-google-cloud)
3. [Activer les APIs nécessaires](#3-activer-les-apis-nécessaires)
4. [Configurer l'écran de consentement OAuth](#4-configurer-lécran-de-consentement-oauth)
5. [Créer les identifiants OAuth (Client ID / Client Secret)](#5-créer-les-identifiants-oauth-client-id--client-secret)
6. [Créer la credential Google Sheets dans n8n](#6-créer-la-credential-google-sheets-dans-n8n)
7. [Configurer le node "Save To Google Sheet"](#7-configurer-le-node-save-to-google-sheet)
8. [Tester le node](#8-tester-le-node)
9. [Notes de sécurité](#9-notes-de-sécurité)

---

## 1. Créer le Google Sheet

1. Aller sur [sheets.google.com](https://sheets.google.com).
2. Dans la galerie de modèles, cliquer sur **Vierge / Blank** (pas un modèle préconçu).
3. Renommer le fichier (en haut à gauche) :
   ```
   Comptabilite_Informatique
   ```
4. Renommer l'onglet en bas (double-clic sur "Feuille 1") :
   ```
   Depenses_Informatique
   ```
5. Sur la première ligne, ajouter les en-têtes de colonnes, une par cellule (A1 à E1) :

   | A | B | C | D | E |
   |---|---|---|---|---|
   | Description | Montant | Type | Categorie | Date |

Le fichier est automatiquement sauvegardé sur Google Drive.

---

## 2. Créer le projet Google Cloud

1. Aller sur [console.cloud.google.com](https://console.cloud.google.com).
2. Se connecter avec le **même compte Google** que celui qui possède le fichier `Comptabilite_Informatique`.
3. Cliquer sur le sélecteur de projet (en haut à gauche) → **"Nouveau projet"**.
4. Nom du projet : `n8n-comptable`.
5. Cliquer sur **"Créer"**, puis sélectionner ce projet dans le sélecteur.

---

## 3. Activer les APIs nécessaires

1. Barre de recherche en haut → taper `Google Sheets API` → cliquer sur le résultat → **"Activer"**.
2. Refaire la même chose pour `Google Drive API` → **"Activer"**.

Ces deux APIs sont indispensables : Sheets pour écrire les lignes, Drive pour localiser le fichier.

---

## 4. Configurer l'écran de consentement OAuth

1. Menu de gauche → **"APIs et services"** → **"Écran de consentement OAuth"** (ou "Google Auth Platform" → **"Get started"** selon la version de l'interface).
2. **App Information** :
   - App name : `n8n Comptable`
   - User support email : votre email
   - Cliquer **"Next"**.
3. **Audience** : choisir **External** → **"Next"**.
4. **Contact Information** : ajouter votre email → **"Next"**.
5. Accepter les conditions → **"Create"**.
6. Aller dans **"Audience"** (menu de gauche) → section **"Test users"** → **"+ Add users"** → ajouter votre adresse email → **"Save"**.

> ⚠️ Tant que l'app est en mode "Testing", seuls les emails ajoutés en Test users peuvent s'authentifier.

---

## 5. Créer les identifiants OAuth (Client ID / Client Secret)

1. Menu de gauche → **"APIs et services"** → **"Identifiants"** (ou **"Clients"**).
2. Cliquer **"+ Créer des identifiants"** → **"ID client OAuth"**.
3. Type d'application → **Application Web**.
4. Nom → `n8n Google Sheets`.
5. Dans n8n, ouvrir la fenêtre de création de credential Google Sheets, copier la valeur affichée dans le champ **"OAuth Redirect URL"** (ex : `https://VOTRE-INSTANCE/rest/oauth2-credential/callback`).
6. Sur Google Cloud, section **"Authorized redirect URIs"** → **"+ Add URI"** → coller l'URL copiée.
7. Cliquer **"Créer"**.
8. Une popup affiche le **Client ID** et le **Client Secret** → les copier.

> ⚠️ Si vous utilisez **ngrok** (tunnel gratuit), l'URL change à chaque redémarrage du tunnel. Il faut alors mettre à jour l'URI de redirection sur Google Cloud à chaque changement, sinon l'autorisation échoue silencieusement (`Unable to sign without access token`).

---

## 6. Créer la credential Google Sheets dans n8n

1. Dans le node `Append row in sheet` (ou via le menu **Credentials** de n8n), cliquer sur **"Credential to connect with"** → **"+ Create New Credential"**.
2. Coller le **Client ID** et le **Client Secret** obtenus à l'étape précédente.
3. Cliquer sur **"Sign in with Google"**.
4. Choisir le compte Google (celui qui possède le fichier `Comptabilite_Informatique`).
5. Si l'écran "Cette application n'est pas vérifiée" apparaît → cliquer **"Paramètres avancés"** → **"Accéder à n8n Comptable (dangereux)"**.
6. Autoriser l'accès à Google Sheets et Google Drive.
7. Vérifier l'apparition du message **"Connection successful"** dans n8n.
8. Cliquer sur **"Save"** pour sauvegarder la credential (étape indispensable, souvent oubliée).

---

## 7. Configurer le node "Save To Google Sheet"

1. Ajouter un node **Google Sheets** → action **"Append Row"** (catégorie "Sheet Within Document Actions").
2. **Credential to connect with** → sélectionner la credential créée à l'étape 6.
3. **Document** → `From List` → sélectionner `Comptabilite_Informatique`.
4. **Sheet** → `From List` → sélectionner `Depenses_Informatique`.
5. **Values to Send** → Mapping Column Mode → **`Map Each Column Manually`**.
6. Renseigner chaque colonne avec une expression (`fx`) :

   | Colonne | Expression |
   |---|---|
   | Description | `{{ $json.description }}` |
   | Montant | `{{ $json.montant }}` |
   | Type | `{{ $json.type }}` |
   | Categorie | `{{ $json.categorie }}` |
   | Date | `{{ $json.date }}` |

7. **Options** → **"+ Add Option"** → **Cell Format** → choisir :
   ```
   Let Google Sheets format
   (Cells are styled as if you typed the values into Google Sheets directly)
   ```
   Cela permet à Google Sheets de reconnaître automatiquement `Montant` comme un nombre et `Date` comme une vraie date.
8. Renommer le node → `Save To Google Sheet`.

---

## 8. Tester le node

1. S'assurer que le node précédent (`Parse LLM JSON Output`) fournit des données de test, par exemple :
   ```json
   {
     "chat_id": 123456789,
     "description": "Abonnement N8N Cloud",
     "montant": 24,
     "type": "Charge",
     "categorie": "Services Informatiques",
     "date": "2026-07-30"
   }
   ```
2. Cliquer sur **"Execute step"** sur le node `Save To Google Sheet`.
3. Ouvrir le Google Sheet dans le navigateur → vérifier qu'une nouvelle ligne est ajoutée :

   | Description | Montant | Type | Categorie | Date |
   |---|---|---|---|---|
   | Abonnement N8N Cloud | 24 | Charge | Services Informatiques | 2026-07-30 |

4. Dans le panneau de sortie n8n, vérifier la présence du champ `updatedRange` (ex : `Depenses_Informatique!A2:E2`), utilisé ensuite par le node `Row Saved Successfully?` pour confirmer l'enregistrement.

---

## 9. Notes de sécurité

- **Ne jamais coller de token/clé API (Telegram, Groq, Google) en clair dans une URL, un node ou un fichier versionné (README, code, capture d'écran).**
- Utiliser systématiquement les **Credentials n8n** (Header Auth, OAuth2, Telegram API) ou des **variables d'environnement**.
- Si un token a été exposé accidentellement (chat, commit git, capture d'écran), le **révoquer immédiatement** :
  - Telegram : via `@BotFather` → `/mybots` → `API Token` → `Revoke current token`.
  - Groq : depuis la console Groq → régénérer la clé.
  - Google : révoquer/regénérer le Client Secret depuis Google Cloud Console si besoin.
- Avec un tunnel **ngrok gratuit**, penser à mettre à jour l'URI de redirection OAuth sur Google Cloud à chaque redémarrage du tunnel (l'URL change).
