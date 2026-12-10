# Installer Brain Dump sur Mac

Brain Dump marche sur les Mac Apple Silicon (M1, M2, M3…) et Intel. Compte 5 minutes.

## 1. Installer l'app

1. Récupère le fichier `Brain Dump_x.y.z_universal.dmg` (envoyé par Mathieu, ou sur la page [Releases](https://github.com/Matz-ai/brain-dump/releases)).
2. Double-clique dessus : une fenêtre s'ouvre.
3. Glisse l'icône **Brain Dump** sur le dossier **Applications**.
4. Éjecte le disque « Brain Dump » (dans le Finder, flèche ⏏ à côté de son nom).

## 2. Premier lancement

L'app n'est pas signée par Apple, donc macOS la bloque la première fois. Au choix :

- **Méthode simple** : dans le dossier Applications, fais **clic droit sur Brain Dump > Ouvrir**, puis **Ouvrir** dans la fenêtre qui apparaît.
  Si macOS ne propose pas « Ouvrir » : va dans **Réglages Système > Confidentialité et sécurité**, descends en bas et clique **Ouvrir quand même** à côté de Brain Dump.
- **Si macOS dit que l'app « est endommagée »** : ouvre l'app **Terminal** (Cmd+Espace, tape « Terminal »), colle cette ligne puis appuie sur Entrée :

  ```
  xattr -cr "/Applications/Brain Dump.app"
  ```

  Relance ensuite Brain Dump normalement.

Il suffit de faire ça une fois.

## 3. Autoriser le micro et l'Accessibilité

Brain Dump a besoin de deux autorisations, dans **Réglages Système > Confidentialité et sécurité** :

- **Micro** : macOS le demande à la première dictée. Clique **Autoriser**.
  Sinon : **Micro** > active **Brain Dump**.
- **Accessibilité** : sert à coller le texte à ta place (Cmd+V).
  **Accessibilité** > active **Brain Dump**. S'il n'est pas dans la liste, clique **+** et choisis-le dans Applications.
- Si macOS demande que Brain Dump contrôle **System Events**, clique **Autoriser** (c'est la même fonction de collage).

Après avoir coché l'Accessibilité, quitte Brain Dump (icône en haut de l'écran > Quitter) et relance-le.

## 4. Réglages au premier lancement

Dans la fenêtre de Brain Dump, onglet des réglages :

- **Clé API Groq** (obligatoire) : crée un compte gratuit sur [console.groq.com](https://console.groq.com), puis **API Keys > Create API Key**, et colle la clé.
- **Langue** : Français.
- **URL Supabase** et **Clé Supabase** (facultatif) : seulement si tu veux garder tes dictées en base. Demande les valeurs à Mathieu.

## 5. Utiliser

Place le curseur où tu veux écrire, puis :

- **Cmd+Shift+Espace** : appuie, parle, appuie de nouveau → le texte est collé.
- **Cmd+Shift+V** : pareil, et la dictée est aussi enregistrée en base (si Supabase est réglé).
- **Cmd+Shift+E** : mode commande (sélectionne un texte, puis dis ce qu'il faut en faire).

Les raccourcis se changent dans les réglages. Le petit voyant flottant indique si Brain Dump écoute.

## En cas de souci

- **Rien ne se colle** : vérifie que Brain Dump est coché dans **Accessibilité**. Après une mise à jour, macOS peut l'oublier : décoche-le, recoche-le, relance l'app.
- **Rien n'est transcrit** : vérifie l'autorisation **Micro** et la clé Groq.
