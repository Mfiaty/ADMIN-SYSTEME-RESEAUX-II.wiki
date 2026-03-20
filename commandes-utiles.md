# Commandes de base — Référence générale

---

## 1. Navigation et fichiers

```bash
pwd                        # Afficher le répertoire courant
ls                         # Lister les fichiers
ls -la                     # Lister avec détails + fichiers cachés
cd /chemin                 # Aller dans un répertoire
cd ..                      # Remonter d'un niveau
cd ~                       # Aller dans le home

mkdir mon-dossier          # Créer un répertoire
mkdir -p a/b/c             # Créer toute l'arborescence d'un coup

cp fichier copie           # Copier un fichier
cp -r dossier/ copie/      # Copier un dossier (récursif)
mv fichier destination     # Déplacer / renommer
rm fichier                 # Supprimer un fichier
rm -rf dossier/            # Supprimer un dossier (⚠️ sans confirmation)

cat fichier                # Afficher le contenu d'un fichier
less fichier               # Afficher page par page (q pour quitter)
head -n 20 fichier         # Afficher les 20 premières lignes
tail -n 20 fichier         # Afficher les 20 dernières lignes
tail -f fichier            # Suivre un fichier en temps réel (logs)

find / -name "fichier"     # Chercher un fichier sur le système
grep "mot" fichier         # Chercher un mot dans un fichier
grep -r "mot" dossier/     # Chercher récursivement dans un dossier
```

---

## 2. Édition de fichiers

```bash
nano fichier               # Ouvrir/créer un fichier dans nano
# Dans nano :
# Ctrl+O → sauvegarder
# Ctrl+X → quitter
# Ctrl+W → rechercher

echo "texte" > fichier     # Écrire dans un fichier (écrase)
echo "texte" >> fichier    # Ajouter à la fin d'un fichier
```

---

## 3. Permissions et utilisateurs

```bash
sudo commande              # Exécuter en tant que root
sudo su                    # Passer en root

chmod 755 fichier          # Changer les permissions
chown user:group fichier   # Changer le propriétaire
chown -R user:group dossier/  # Récursif

whoami                     # Afficher l'utilisateur courant
id                         # Afficher user + groupes

adduser <nom>              # Créer un utilisateur
usermod -aG groupe user    # Ajouter un user à un groupe
groups <user>              # Voir les groupes d'un utilisateur
```

---

## 4. Services systemd

```bash
sudo systemctl start <service>      # Démarrer
sudo systemctl stop <service>       # Arrêter
sudo systemctl restart <service>    # Redémarrer
sudo systemctl status <service>     # Voir l'état + derniers logs
sudo systemctl enable <service>     # Démarrer automatiquement au boot
sudo systemctl disable <service>    # Désactiver le démarrage auto

journalctl -u <service>             # Voir tous les logs d'un service
journalctl -u <service> -f          # Suivre les logs en temps réel
```

---

## 5. Réseau

```bash
ip addr                    # Voir les interfaces réseau et IPs
ip route                   # Voir la table de routage

ping <IP ou hostname>      # Tester la connectivité
ping -c 4 8.8.8.8          # Envoyer 4 paquets seulement

ss -tlnp                   # Ports TCP en écoute + processus associé
ss -ulnp                   # Ports UDP en écoute
netstat -tlnp              # Équivalent à ss (si installé)

nmap <IP>                  # Scanner les ports ouverts d'une machine
nmap -p- <IP>              # Scanner TOUS les ports

dig <domaine>              # Résolution DNS
dig @<serveur> <domaine>   # Interroger un serveur DNS spécifique
dig <domaine> +dnssec      # Résolution avec infos DNSSEC
nslookup <domaine>         # Alternative à dig

curl http://<IP ou domaine>   # Faire une requête HTTP
wget http://<URL>             # Télécharger un fichier

cat /etc/resolv.conf       # Voir le résolveur DNS configuré
```

---

## 6. Processus

```bash
ps aux                     # Lister tous les processus
ps aux | grep nginx        # Filtrer les processus par nom

kill <PID>                 # Arrêter un processus
kill -9 <PID>              # Forcer l'arrêt

top                        # Moniteur de processus interactif (q pour quitter)
htop                       # Version améliorée de top (si installé)
```

---

## 7. SSH

```bash
# Connexion au VPS du groupe :
ssh -p 54321 maelys@91.134.137.247

ssh user@IP                        # Se connecter
ssh -p 2222 user@IP                # Sur un port custom
ssh -i ~/.ssh/ma_cle user@IP       # Avec une clé spécifique

scp fichier user@IP:/chemin/       # Copier un fichier vers un serveur distant
scp -r dossier/ user@IP:/chemin/   # Copier un dossier entier
scp -P 2222 fichier user@IP:/dest/ # Sur un port custom

# Générer une paire de clés SSH :
ssh-keygen -t ed25519 -C "description"
# → Clé privée : ~/.ssh/id_ed25519
# → Clé publique : ~/.ssh/id_ed25519.pub

ssh-copy-id -p 2222 user@IP        # Copier sa clé publique sur un serveur
```

---

## 8. Divers utiles

```bash
history                    # Voir les dernières commandes tapées
!!                         # Relancer la dernière commande
sudo !!                    # Relancer la dernière commande en sudo

clear                      # Vider le terminal (ou Ctrl+L)

apt update                 # Mettre à jour la liste des paquets
apt upgrade -y             # Mettre à jour les paquets installés
apt install <paquet>       # Installer un paquet
apt remove <paquet>        # Désinstaller un paquet

df -h                      # Espace disque disponible
du -sh dossier/            # Taille d'un dossier

tar -czf archive.tar.gz dossier/   # Compresser un dossier
tar -xzf archive.tar.gz            # Décompresser

# Pipe | → envoyer la sortie d'une commande vers une autre :
docker inspect dns | grep IPAddress
cat /etc/passwd | grep mon-user

# Redirection :
commande > fichier         # Écrire la sortie dans un fichier (écrase)
commande >> fichier        # Ajouter la sortie à la fin d'un fichier
commande 2>&1 | less       # Voir stdout + stderr ensemble
```