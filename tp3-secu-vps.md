# TP3 — Sécurisation du VPS

---

## 1. Mettre à jour le système

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Changer le port SSH par défaut (22 → autre)

```bash
sudo nano /etc/ssh/sshd_config
# Modifier ou décommenter :
Port 2222   # (ou autre port de ton choix)

sudo systemctl restart sshd
```

> ⚠️ Ouvrir le nouveau port dans le pare-feu **avant** de fermer la session, sinon tu te bloques dehors.  
> Se reconnecter avec : `ssh -p 2222 user@IP`

---

## 3. Créer un utilisateur non-root avec sudo

```bash
sudo adduser <nom_utilisateur>
sudo usermod -aG sudo <nom_utilisateur>    # Droits sudo
sudo usermod -aG docker <nom_utilisateur>  # Accès Docker sans sudo

# Vérifier la connexion SSH avec ce nouvel utilisateur AVANT l'étape suivante :
ssh -p 2222 <nom_utilisateur>@IP
```

---

## 4. Désactiver l'accès SSH root

```bash
sudo nano /etc/ssh/sshd_config
# Modifier :
PermitRootLogin no

sudo systemctl restart sshd
```

---

## 5. Configurer le pare-feu avec ufw

```bash
sudo apt install ufw

# Autoriser le port SSH custom et DNS :
sudo ufw allow 2222/tcp    # SSH (ton port custom)
sudo ufw allow 53/tcp
sudo ufw allow 53/udp

# Activer le pare-feu :
sudo ufw enable
sudo ufw status            # Vérifier les règles actives
```

**Vérifier depuis l'extérieur avec nmap :**
```bash
nmap -p- <IP_du_VPS>       # Scanner tous les ports
# Seuls les ports autorisés doivent apparaître comme "open"
```

**Identifier les services qui tournent inutilement :**
```bash
sudo netstat -tlnp          # ou ss -tlnp
# Si un service est inutile → sudo systemctl stop <service> && sudo systemctl disable <service>
```

---

## 6. Installer et configurer Fail2Ban contre le brute-force SSH

```bash
sudo apt install fail2ban

# Créer un fichier de config local (ne pas modifier l'original) :
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

**Paramètres à vérifier/modifier dans `jail.local` :**
```ini
[sshd]
enabled  = true
port     = 2222       # Ton port SSH custom
maxretry = 5          # Tentatives avant bannissement
bantime  = 600        # Durée du ban en secondes (10 min)
findtime = 600        # Fenêtre d'observation
```

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo fail2ban-client status sshd   # Vérifier que la jail SSH est active
```

---

## 7. Mettre en place l'authentification SSH par clé + désactiver le mot de passe

**Sur ta machine locale — générer une paire de clés :**
```bash
ssh-keygen -t ed25519 -C "mon-vps"
# → Génère ~/.ssh/id_ed25519 (privée) et ~/.ssh/id_ed25519.pub (publique)
```

**Copier la clé publique sur le VPS :**
```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 <utilisateur>@<IP>
# ou manuellement :
cat ~/.ssh/id_ed25519.pub   # Copier le contenu
# Sur le VPS :
mkdir -p ~/.ssh && nano ~/.ssh/authorized_keys   # Coller la clé publique
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
```

**Tester la connexion par clé avant de désactiver le mot de passe :**
```bash
ssh -p 2222 -i ~/.ssh/id_ed25519 <utilisateur>@<IP>   # ✅ doit fonctionner sans mot de passe
```

**Désactiver l'authentification par mot de passe :**
```bash
sudo nano /etc/ssh/sshd_config
# Modifier :
PasswordAuthentication no

sudo systemctl restart sshd
```

---

## 8. Prise en main du VPS — déployer un site web public

**Vérifier que Docker est installé :**
```bash
docker run hello-world
```

**Autoriser le port 80 dans le pare-feu :**
```bash
sudo ufw allow 80/tcp
sudo ufw status
```

**Déployer un site statique dans un container nginx :**
```bash
mkdir ~/monsite && echo "<h1>Mon VPS fonctionne !</h1>" > ~/monsite/index.html

docker run -d -p 80:80 \
  --name monsite \
  --mount type=bind,source="$HOME/monsite",target=/usr/share/nginx/html/ \
  nginx
```

**Vérifier depuis un navigateur :**
```
http://<IP_du_VPS>   → page visible publiquement ✅
```