<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP1 — Découverte de Docker</h1>
<blockquote>
<p><strong>Objectif :</strong> Comprendre et manipuler les bases de Docker : images, containers, ports, Dockerfile.<br>
<strong>Cours semi-ouvert</strong> — Ce wiki sert de référence rapide pendant l'évaluation.</p>
</blockquote>
<hr>

<h2>1. Concepts clés à retenir</h2>

Terme | Définition rapide
-- | --
Image | Modèle en lecture seule (comme un template de VM). Elle contient l'OS + le logiciel.
Container | Instance en cours d'exécution d'une image. On peut en lancer plusieurs depuis la même image.
Docker Hub | Registre public en ligne où sont stockées les images officielles.
Dockerfile | Fichier texte contenant les instructions pour construire une image custom.
Publication de port | Redirection d'un port de l'hôte vers un port du container (-p hôte:container).
Couches (layers) | Une image est composée de couches empilées. Chaque instruction du Dockerfile = une couche.


<p><strong>Construire l'image :</strong></p>
<pre><code class="language-bash">docker build -t mon-nginx-custom .
#              ^                 ^
#              nom de l'image    contexte = répertoire courant
</code></pre>
<p><strong>Tester l'image :</strong></p>
<pre><code class="language-bash">docker run -p 80:80 mon-nginx-custom
</code></pre>
<hr>
<h2>5. Exercices récapitulatifs</h2>
<h3>5.1 Serveur Apache</h3>
<pre><code class="language-bash"># Image officielle Apache sur Docker Hub : httpd
docker run -p 80:80 --name mon-apache httpd
</code></pre>
<p><strong>Dockerfile Apache avec 2 virtualhosts (ports 80 et 8080) :</strong></p>
<pre><code class="language-dockerfile">FROM httpd:latest

COPY httpd.conf /usr/local/apache2/conf/httpd.conf
COPY site1/ /usr/local/apache2/htdocs/
COPY site2/ /var/www/site2/

EXPOSE 80
EXPOSE 8080
</code></pre>
<pre><code class="language-bash">docker run -p 80:80 -p 8080:8080 mon-apache
</code></pre>
<hr>
<h3>5.2 Résolveur Bind DNS</h3>
<pre><code class="language-bash"># Chercher une image Bind sur Docker Hub (ex: internetsystemsconsortium/bind9)
docker pull internetsystemsconsortium/bind9:9.18
</code></pre>
<blockquote>
<p>⚠️ DNS utilise le <strong>protocole UDP</strong> (et TCP) sur le port <strong>53</strong>.<br>
Il faut publier les deux :</p>
</blockquote>
<pre><code class="language-bash">docker run -p 53:53/udp -p 53:53/tcp --name mon-dns internetsystemsconsortium/bind9:9.18
</code></pre>
<p><strong>Tester :</strong></p>
<pre><code class="language-bash">dig @127.0.0.1 google.com
# ou
nslookup google.com 127.0.0.1
</code></pre>
<p><strong>Config forwarder vers 8.8.8.8 (<code>named.conf.options</code>) :</strong></p>
<pre><code>options {
    forwarders {
        8.8.8.8;
    };
    forward only;
};
</code></pre>
<p><strong>Dockerfile Bind :</strong></p>
<pre><code class="language-dockerfile">FROM internetsystemsconsortium/bind9:9.18

COPY named.conf.options /etc/bind/named.conf.options

EXPOSE 53/udp
EXPOSE 53/tcp
</code></pre>
<p><strong>Preuve Wireshark :</strong><br>
Dans la capture, on voit une requête DNS partant vers <code>8.8.8.8</code> → le container forward bien les requêtes.</p>
<hr>
<h3>5.3 Container avec script Python</h3>
<p><strong>Script <code>afficher_heure.py</code> :</strong></p>
<pre><code class="language-python">from datetime import datetime
now = datetime.now()
print(f"Nous sommes le {now.date()} à {now.time()}")
</code></pre>
<p><strong>Dockerfile :</strong></p>
<pre><code class="language-dockerfile">FROM python:3.11-slim

COPY afficher_heure.py /app/afficher_heure.py

CMD ["python", "/app/afficher_heure.py"]
</code></pre>
<p><strong>Build &amp; run :</strong></p>
<pre><code class="language-bash">docker build -t affiche-heure .
docker run affiche-heure
# → Nous sommes le 2025-xx-xx à xx:xx:xx
# Le container s'arrête aussitôt (comportement voulu)
</code></pre>
<hr>
<h2>Mémo — Commandes essentielles</h2>
<pre><code class="language-bash"># Containers
docker run &lt;image&gt;                  # Créer et démarrer un container
docker run -it &lt;image&gt; bash         # Mode interactif
docker run -p hôte:container &lt;img&gt;  # Avec publication de port
docker run -d &lt;image&gt;               # Mode détaché (background)
docker container ls                 # Containers en cours
docker container ls -a              # Tous les containers
docker container stop &lt;nom/id&gt;      # Arrêter
docker container rm &lt;nom/id&gt;        # Supprimer
docker exec -it &lt;nom&gt; /bin/bash     # Ouvrir un shell dans un container actif
docker inspect &lt;nom&gt;                # Infos détaillées

# Images
docker image ls                     # Lister les images locales
docker pull &lt;image&gt;                 # Télécharger une image
docker rmi &lt;image&gt;                  # Supprimer une image
docker build -t &lt;nom&gt; .             # Construire depuis un Dockerfile
docker container commit &lt;c&gt; &lt;img&gt;   # Créer image depuis container
</code></pre></body></html><!--EndFragment-->
</body>
</html># TP1 — Découverte de Docker

> **Objectif :** Comprendre et manipuler les bases de Docker : images, containers, ports, Dockerfile.  
> **Cours semi-ouvert** — Ce wiki sert de référence rapide pendant l'évaluation.

---

## 1. Concepts clés à retenir

| Terme | Définition rapide |
|---|---|
| **Image** | Modèle en lecture seule (comme un template de VM). Elle contient l'OS + le logiciel. |
| **Container** | Instance en cours d'exécution d'une image. On peut en lancer plusieurs depuis la même image. |
| **Docker Hub** | Registre public en ligne où sont stockées les images officielles. |
| **Dockerfile** | Fichier texte contenant les instructions pour construire une image custom. |
| **Publication de port** | Redirection d'un port de l'hôte vers un port du container (`-p hôte:container`). |
| **Couches (layers)** | Une image est composée de couches empilées. Chaque instruction du Dockerfile = une couche. |

---

## 2. Premier container

### 2.1 Hello World

```bash
docker run hello-world
```

**Ce qui se passe :**
1. Docker cherche l'image `hello-world` en local → elle n'existe pas.
2. Docker la télécharge automatiquement depuis le **Docker Hub**.
3. Un container est créé et exécuté → il affiche un message de bienvenue, puis **s'arrête**.

> 💡 C'est le comportement normal : un container s'arrête quand son processus principal se termine.

---

### 2.2 Observer un container

```bash
docker container ls -a
```

> L'option `-a` (all) est importante : sans elle, on ne voit que les containers **en cours d'exécution**.  
> `hello-world` s'étant arrêté, il n'apparaîtrait pas sans `-a`.

**Informations disponibles dans la sortie :**

| Colonne | Explication |
|---|---|
| `CONTAINER ID` | Identifiant unique (ex: `a1b2c3d4e5f6`) |
| `IMAGE` | Nom de l'image utilisée (ici `hello-world`) |
| `COMMAND` | La commande exécutée au démarrage |
| `STATUS` | État actuel (`Exited`, `Up X minutes`, etc.) |
| `NAMES` | Nom auto-généré ou défini manuellement |

---

### 2.3 Les images

```bash
docker image ls
```

Affiche toutes les images présentes **localement** sur la machine.  
On y retrouve `hello-world` — elle a été téléchargée lors du `docker run`.

**Supprimer une image inutilisée :**
```bash
docker image rm hello-world
# ou
docker rmi hello-world
```

> ⚠️ On ne peut pas supprimer une image si un container (même arrêté) l'utilise encore.  
> Il faut d'abord supprimer le container : `docker container rm <id>`

---

## 3. Utiliser un container

### 3.1 Interagir avec un container

```bash
docker run -it ubuntu bash
```

**Explication des options :**

| Option | Rôle |
|---|---|
| `-i` | Mode **interactif** : garde stdin ouvert |
| `-t` | Alloue un **pseudo-terminal** (TTY) pour avoir un vrai shell |
| `bash` | Commande unique exécutée par le container |

**Vérifications utiles à l'intérieur du container :**

```bash
ps aux          # Liste les processus → seul bash (PID 1) et ps sont présents
whoami          # → root (par défaut dans Docker)
cat /etc/resolv.conf   # Voir le résolveur DNS du container
ping 8.8.8.8    # Tester l'accès Internet
```

> 💡 Le container a accès à Internet via le bridge réseau de Docker.  
> Son résolveur est généralement `127.0.0.11` (DNS interne Docker).

**Quitter le container :**
```bash
exit   # Quitte bash → le container s'arrête automatiquement
```

---

### 3.2 Inspecter un container

```bash
docker inspect <nom_ou_id_container>
# Filtrer avec grep :
docker inspect <nom> | grep IPAddress
docker inspect <nom> | grep Ports
```

**Informations utiles :**
- **Adresse IP** du container sur le réseau interne Docker (ex: `172.17.0.2`)
- **Ports ouverts** : par défaut, aucun port n'est exposé vers l'hôte

---

### 3.3 Faire tourner un service (nginx)

**Lancer nginx sans publication de port :**
```bash
docker run --name=mon-serveur-web nginx
```
→ nginx tourne sur le **port 80 du container**, mais il est **inaccessible depuis l'hôte**.

**Lancer nginx avec publication de port :**
```bash
docker run -p 80:80 --name mon-serveur-web nginx
```

| Syntaxe `-p` | Signification |
|---|---|
| `-p 80:80` | Port 80 de l'hôte → Port 80 du container |
| `-p 8080:80` | Port 8080 de l'hôte → Port 80 du container |

**Vérifier que ça fonctionne :**
- Ouvrir `http://localhost` dans le navigateur → page d'accueil nginx ✅
- Sur Linux : `netstat -tlnp` → on voit le port 80 en écoute

> 💡 Sans `-p`, le port n'est visible que depuis l'intérieur du réseau Docker.  
> Avec `-p`, Docker crée une règle `iptables` (Linux) pour rediriger le trafic.

---

## 4. Construire des images

### 4.1 Figer un container — `commit`

Après avoir modifié manuellement un container (ex: édité `index.html`, installé `nano`), on peut **sauvegarder son état** sous forme d'image :

```bash
docker container commit <nom_container> <nom_image>
# Exemple :
docker container commit mon-serveur-web mon-nginx-custom
```

**Vérifier la nouvelle image :**
```bash
docker image ls   # mon-nginx-custom doit apparaître
```

**Relancer un container depuis cette image :**
```bash
docker run -p 80:80 mon-nginx-custom
```

> ⚠️ Inconvénient du commit : l'image n'est pas reproductible facilement.  
> Il faut documenter manuellement ce qu'on a fait. → Préférer le **Dockerfile**.

---

### 4.2 Créer une image via Dockerfile

**Structure du répertoire de travail :**
```
mon-projet/
├── Dockerfile
└── index.html
```

**Contenu du Dockerfile :**
```dockerfile
FROM nginx:latest          # Image de base

RUN apt update             # Met à jour les paquets
RUN apt install -y nano net-tools   # Installe des outils

COPY index.html /usr/share/nginx/html   # Copie notre page d'accueil
```

**Explication des instructions Dockerfile :**

| Instruction | Rôle |
|---|---|
| `FROM` | Image de base (obligatoire, toujours en premier) |
| `RUN` | Exécute une commande pendant la construction de l'image |
| `COPY` | Copie un fichier de l'hôte vers l'image |
| `CMD` / `ENTRYPOINT` | Commande lancée au démarrage du container |

**Construire l'image :**
```bash
docker build -t mon-nginx-custom .
#              ^                 ^
#              nom de l'image    contexte = répertoire courant
```

**Tester l'image :**
```bash
docker run -p 80:80 mon-nginx-custom
```

---

## 5. Exercices récapitulatifs

### 5.1 Serveur Apache

```bash
# Image officielle Apache sur Docker Hub : httpd
docker run -p 80:80 --name mon-apache httpd
```

**Dockerfile Apache avec 2 virtualhosts (ports 80 et 8080) :**
```dockerfile
FROM httpd:latest

COPY httpd.conf /usr/local/apache2/conf/httpd.conf
COPY site1/ /usr/local/apache2/htdocs/
COPY site2/ /var/www/site2/

EXPOSE 80
EXPOSE 8080
```

```bash
docker run -p 80:80 -p 8080:8080 mon-apache
```

---

### 5.2 Résolveur Bind DNS

```bash
# Chercher une image Bind sur Docker Hub (ex: internetsystemsconsortium/bind9)
docker pull internetsystemsconsortium/bind9:9.18
```

> ⚠️ DNS utilise le **protocole UDP** (et TCP) sur le port **53**.  
> Il faut publier les deux :

```bash
docker run -p 53:53/udp -p 53:53/tcp --name mon-dns internetsystemsconsortium/bind9:9.18
```

**Tester :**
```bash
dig @127.0.0.1 google.com
# ou
nslookup google.com 127.0.0.1
```

**Config forwarder vers 8.8.8.8 (`named.conf.options`) :**
```
options {
    forwarders {
        8.8.8.8;
    };
    forward only;
};
```

**Dockerfile Bind :**
```dockerfile
FROM internetsystemsconsortium/bind9:9.18

COPY named.conf.options /etc/bind/named.conf.options

EXPOSE 53/udp
EXPOSE 53/tcp
```

**Preuve Wireshark :**  
Dans la capture, on voit une requête DNS partant vers `8.8.8.8` → le container forward bien les requêtes.

---

### 5.3 Container avec script Python

**Script `afficher_heure.py` :**
```python
from datetime import datetime
now = datetime.now()
print(f"Nous sommes le {now.date()} à {now.time()}")
```

**Dockerfile :**
```dockerfile
FROM python:3.11-slim

COPY afficher_heure.py /app/afficher_heure.py

CMD ["python", "/app/afficher_heure.py"]
```

**Build & run :**
```bash
docker build -t affiche-heure .
docker run affiche-heure
# → Nous sommes le 2025-xx-xx à xx:xx:xx
# Le container s'arrête aussitôt (comportement voulu)
```

---

## Mémo — Commandes essentielles

```bash
# Containers
docker run <image>                  # Créer et démarrer un container
docker run -it <image> bash         # Mode interactif
docker run -p hôte:container <img>  # Avec publication de port
docker run -d <image>               # Mode détaché (background)
docker container ls                 # Containers en cours
docker container ls -a              # Tous les containers
docker container stop <nom/id>      # Arrêter
docker container rm <nom/id>        # Supprimer
docker exec -it <nom> /bin/bash     # Ouvrir un shell dans un container actif
docker inspect <nom>                # Infos détaillées

# Images
docker image ls                     # Lister les images locales
docker pull <image>                 # Télécharger une image
docker rmi <image>                  # Supprimer une image
docker build -t <nom> .             # Construire depuis un Dockerfile
docker container commit <c> <img>   # Créer image depuis container
```
