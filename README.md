# Mlops
# Rapport de Résolution - Problème d'Authentification SSH avec GitHub

## 📋 Aperçu du Problème

**Date**: 19 Octobre 2024  
**Problème**: Échec d'authentification SSH lors de la connexion à GitHub  
**Message d'erreur**: `git@github.com: Permission denied (publickey)`

## 🔍 Symptômes Initiaux

L'utilisateur a rencontré les problèmes suivants lors de la tentative de connexion à GitHub via SSH :

```
❯ ssh -T git@github.com
git@github.com: Permission denied (publickey)
```

## 🕵️‍♂️ Processus d'Investigation

### Étape 1: Découverte des Clés SSH Existantes
Nous avons d'abord examiné les clés SSH existantes dans le système :

```bash
ls -al ~/.ssh/
```

**Constats :**
- Plusieurs paires de clés RSA présentes :
  - `id_rsa` (clé primaire)
  - `idtp_rsa` (clé souhaitée pour GitHub)
  - `idgithub_rsa` (nouvelle clé créée)
- Problèmes de propriété et permissions détectés

### Étape 2: Analyse Détaillée de Connexion SSH
Nous avons effectué une analyse de connexion détaillée :

```bash
ssh -vT git@github.com
```

**Constats Critiques :**
- SSH proposait automatiquement `id_rsa` au lieu de la clé souhaitée `idtp_rsa`
- Le processus d'authentification montrait :
  ```
  Offering public key: /home/core/.ssh/id_rsa RSA SHA256:ykAnPm85MGPVlh8UZjJrXxIXuFmN4qzyOuluXh0FTwY agent
  Authentications that can continue: publickey
  ```
- GitHub rejetait toutes les tentatives d'authentification

### Étape 3: Découverte de l'Environnement Shell
Nous avons identifié que l'utilisateur utilisait **fish shell**, ce qui nécessitait une syntaxe différente pour la gestion des agents SSH.

## 🛠️ Étapes de Résolution

### Phase 1: Corrections des Permissions et Propriété

**Solution** :
```bash
# Correction de la propriété (la clé appartenait à root)
sudo chown core:core ~/.ssh/idtp_rsa*

# Définition des permissions correctes
chmod 600 ~/.ssh/idtp_rsa      # Clé privée - lecture/écriture propriétaire seulement
chmod 644 ~/.ssh/idtp_rsa.pub  # Clé publique - lisible par les autres
```

### Phase 2: Configuration de l'Agent SSH

**Solution** :
```bash
# Pour fish shell
set -x SSH_AUTH_SOCK /tmp/ssh-pXMGfsZI2G3M/agent.49767
set -x SSH_AGENT_PID 49767

# Ajout de la clé spécifique à l'agent
ssh-add ~/.ssh/idtp_rsa

# Vérification du chargement réussi de la clé
ssh-add -l
```

### Phase 3: Configuration du Fichier SSH

**Solution** : Création du fichier `~/.ssh/config` :

```ssh-config
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/idgithub_rsa
    IdentitiesOnly yes
```

### Phase 4: Enregistrement de la Clé SSH sur GitHub

**Processus** :
1. Affichage du contenu de la clé publique
2. Copie de la sortie complète de la clé publique
3. Ajout sur GitHub via Settings → SSH and GPG keys → New SSH key
4. Vérification de l'acceptation de la clé sur la plateforme GitHub

## ✅ Vérification Finale

**Test de Connexion Réussi** :
```bash
❯ ssh -T git@github.com
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Réponses aux Questions du TP Git

### Partie 1 - Question 4
**Comment vérifier la configuration actuelle de Git ?**
```bash
git config --list
# ou pour des paramètres spécifiques
git config user.name
git config user.email
```

### Partie 1 - Question 5  
**Comment modifier votre adresse e-mail si mal configurée ?**
```bash
git config --global user.email "nouvelle@email.com"
```

### Partie 2 - Question 6
**Comment ajouter un README.md après coup ?**
```bash
echo "# Mon Projet ML" > README.md
git add README.md
git commit -m "Ajout du README"
git push origin main
```

### Partie 2 - Question 7
**Comment définir un dépôt distant ?**
```bash
git remote add origin git@github.com:username/repo-name.git
git branch -M main
git push -u origin main
```

### Partie 3 - Question 3
**Comment annuler les modifications locales avant l'ajout à l'index ?**
```bash
git checkout -- nom_du_fichier
# ou pour tous les fichiers modifiés
git checkout -- .
```

### Partie 3 - Question 4
**Comment visualiser les fichiers prêts à être committés ?**
```bash
git status
# ou pour plus de détails
git diff --staged
```

### Partie 4 - Question 4
**Comment suivre un dépôt distant et récupérer toutes les branches ?**
```bash
git remote add origin URL_DU_DEPOT
git fetch --all
```

### Partie 4 - Question 5
**Comment supprimer une branche locale après fusion ?**
```bash
git branch -d nom_de_la_branche
# ou pour forcer la suppression
git branch -D nom_de_la_branche
```

### Partie 5 - Question 8
**Comment interrompre un rebase en cours ?**
```bash
git rebase --abort
```

### Partie 5 - Question 9
**Comment lister les commits avant un rebase ?**
```bash
git log master..experiment-eda
# ou pour voir les différences
git diff master..experiment-eda
```

---

## 🚀 Prochaines Étapes Recommandées

### 1. **Automatisation du Setup SSH**
- Créer un script de configuration automatique des clés SSH
- Documenter le processus pour différents shells (bash, zsh, fish)

### 2. **Sécurité Avancée**
- Implémenter des clés SSH avec expiration
- Configurer l'authentification à deux facteurs
- Utiliser des clés ED25519 plus sécurisées

### 3. **Intégration dans le Workflow MLOps**
- Configurer des hooks Git pour la validation de code
- Mettre en place des tests automatiques avec GitHub Actions
- Implémenter le versioning de modèles ML avec DVC

### 4. **Collaboration d'Équipe**
- Établir des conventions de commit pour l'équipe
- Configurer des branches protégées et des revues de code
- Mettre en place des templates de pull requests

### 5. **Monitoring et Maintenance**
- Surveiller régulièrement les clés SSH actives
- Mettre à jour périodiquement les clés
- Documenter les procédures de dépannage

---

**Statut**: ✅ **PROBLÈME RÉSOLU**  
**Prochaines Actions**: Implémentation des recommandations ci-dessus pour optimiser le workflow Git/MLOps.
