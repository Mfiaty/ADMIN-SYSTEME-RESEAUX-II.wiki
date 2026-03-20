<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP2 — Volumes, Réseaux &amp; Docker Compose</h1>
<hr>
<h2>1. Préparation — Image <code>custom-nginx</code></h2>
<pre><code class="language-dockerfile">FROM nginx:latest
RUN apt update &amp;&amp; apt install -y nano iproute2 iputils-ping net-tools
</code></pre>
<pre><code class="language-bash">docker build -t custom-nginx .
</code></pre>
<hr>
<h2>2. Volumes</h2>
<h3>2.1 Bind Mount</h3>
<p>Lier un dossier de l'hôte au container — modifications visibles en temps réel des deux côtés.</p>
<pre><code class="language-bash">mkdir html &amp;&amp; echo "&lt;h1&gt;Test&lt;/h1&gt;" &gt; html/index.html

docker run -p 80:80 --name web \
  --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \
  custom-nginx
# Modifier html/index.html → rafraîchir le navigateur → changement immédiat ✅

docker stop web &amp;&amp; docker rm web
</code></pre>
<h3>2.2 Volume Docker</h3>
<p>Stockage géré par Docker, partageable entre containers.</p>
<pre><code class="language-bash">docker run -p 80:80 --name web-volume \
  --mount source=mon-volume,target=/usr/share/nginx/html/ \
  custom-nginx

docker volume inspect mon-volume   # Voir l'emplacement sur l'hôte

# Modifier le contenu depuis le container :
docker exec -it web-volume bash
echo "&lt;h1&gt;Modifié&lt;/h1&gt;" &gt; /usr/share/nginx/html/index.html

# 2e container sur le même volume → même page :
docker run -p 81:80 --name web-volume2 \
  --mount source=mon-volume,target=/usr/share/nginx/html/ \
  custom-nginx
</code></pre>
<h3>2.3 Comparaison</h3>

  | Bind Mount | Volume Docker
-- | -- | --
Édition depuis l'hôte | ✅ Direct | ⚠️ Déconseillé
Partage entre containers | ✅ | ✅
Usage | Dev / config live | Production
Portabilité | ❌ Chemin hôte fixe | ✅


<hr>
<h2>4. Docker Compose</h2>
<p>Décrit toute une infrastructure dans un seul fichier YAML.</p>
<blockquote>
<p>⚠️ Indentation = <strong>espaces uniquement</strong>.</p>
</blockquote>
<pre><code class="language-yaml">version: "3"
name: tp2
services:
  web1:
    image: custom-nginx
    ports:
      - 80:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
  web2:
    image: custom-nginx
    ports:
      - 81:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
volumes:
  web-volume:
networks:
  my-net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.1.0/24
</code></pre>
<pre><code class="language-bash">docker-compose up -d        # Lancer
docker-compose down         # Arrêter + supprimer
docker-compose down -v      # + supprimer les volumes
docker-compose ps / logs    # État / logs
</code></pre>
<blockquote>
<p>Objets préfixés par <code>name</code> : <code>tp2-web1-1</code>, <code>tp2-my-net</code>, etc.</p>
</blockquote>
<hr>
<h2>5. Exercices</h2>
<h3>5.1 Infra multi-containers</h3>
<pre><code class="language-yaml">version: "3"
name: exo1
services:
  containerA:
    image: custom-nginx
    volumes:
      - Volume1:/app
      - /src:/src           # Bind Mount vers /src hôte
    networks:
      - Reseau1
  containerB:
    image: custom-nginx
    volumes:
      - Volume1:/app1
      - Volume2:/app2
    networks:
      - Reseau1
      - Reseau2
  containerC:
    image: custom-nginx
    volumes:
      - Volume2:/app
    networks:
      - Reseau2
volumes:
  Volume1:
  Volume2:
networks:
  Reseau1:
    driver: bridge
  Reseau2:
    driver: bridge
</code></pre>
<pre><code class="language-bash"># Validation :
docker exec -it exo1-containerA-1 ping exo1-containerB-1   # ✅
docker exec -it exo1-containerC-1 ping exo1-containerB-1   # ✅
docker exec -it exo1-containerA-1 ping exo1-containerC-1   # ❌ pas de réseau commun
</code></pre>
<h3>5.2 Exemple cours (web + DB)</h3>
<pre><code class="language-yaml">version: "3"
name: app-web-exemple
services:
  web:
    image: nginx
    ports:
      - 3000:80
    networks:
      - net
    volumes:
      - ./src:/app          # Bind Mount
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql   # Volume Docker
    networks:
      - net
    environment:
      - MYSQL_ROOT_PASSWORD=my-secure-pwd
volumes:
  db-data:
networks:
  net:
</code></pre>
<pre><code class="language-bash">docker-compose up -d
curl http://localhost:3000
docker exec -it app-web-exemple-db-1 mysql -uroot -pmy-secure-pwd
</code></pre></body></html><!--EndFragment-->
</body>
</html># TP2 — Volumes, Réseaux & Docker Compose

## Table des matières
1. [[Préparation](https://claude.ai/chat/45b6bb38-dca4-497b-b623-d9ad44d87986#1-pr%C3%A9paration)](#1-préparation)
2. [[Volumes](https://claude.ai/chat/45b6bb38-dca4-497b-b623-d9ad44d87986#2-volumes)](#2-volumes)
3. [[Réseaux](https://claude.ai/chat/45b6bb38-dca4-497b-b623-d9ad44d87986#3-r%C3%A9seaux)](#3-réseaux)
4. [[Docker Compose](https://claude.ai/chat/45b6bb38-dca4-497b-b623-d9ad44d87986#4-docker-compose)](#4-docker-compose)
5. [[Exercices](https://claude.ai/chat/45b6bb38-dca4-497b-b623-d9ad44d87986#5-exercices)](#5-exercices)

---

## 1. Préparation — Image `custom-nginx`

```dockerfile
FROM nginx:latest
RUN apt update && apt install -y nano iproute2 iputils-ping net-tools
```
```bash
docker build -t custom-nginx .
```

---

## 2. Volumes

### 2.1 Bind Mount
Lier un dossier de l'hôte au container — modifications visibles en temps réel des deux côtés.

```bash
mkdir html && echo "<h1>Test</h1>" > html/index.html

docker run -p 80:80 --name web \
  --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \
  custom-nginx
# Modifier html/index.html → rafraîchir le navigateur → changement immédiat ✅

docker stop web && docker rm web
```

### 2.2 Volume Docker
Stockage géré par Docker, partageable entre containers.

```bash
docker run -p 80:80 --name web-volume \
  --mount source=mon-volume,target=/usr/share/nginx/html/ \
  custom-nginx

docker volume inspect mon-volume   # Voir l'emplacement sur l'hôte

# Modifier le contenu depuis le container :
docker exec -it web-volume bash
echo "<h1>Modifié</h1>" > /usr/share/nginx/html/index.html

# 2e container sur le même volume → même page :
docker run -p 81:80 --name web-volume2 \
  --mount source=mon-volume,target=/usr/share/nginx/html/ \
  custom-nginx
```

### 2.3 Comparaison

| | Bind Mount | Volume Docker |
|---|---|---|
| Édition depuis l'hôte | ✅ Direct | ⚠️ Déconseillé |
| Partage entre containers | ✅ | ✅ |
| Usage | Dev / config live | Production |
| Portabilité | ❌ Chemin hôte fixe | ✅ |

---

## 3. Réseaux

### 3.1 Bridge par défaut
```bash
docker inspect <nom> | grep IPAddress   # IP du container
docker exec -it web-volume ip addr      # Interfaces réseau
docker exec -it web-volume ping <IP>    # Ping inter-containers ✅
# ❌ Pas de résolution DNS par nom → IP obligatoire
```

### 3.2 Réseau custom

```bash
docker network create my-net
docker network inspect my-net           # Voir le subnet

docker run --net=my-net --name=web-my-net custom-nginx
docker run -it --net=my-net --name=web-my-net2 custom-nginx bash
ping web-my-net    # ✅ DNS par nom (interne Docker)

# Subnet et IP fixes :
docker network create --subnet=10.10.10.0/24 custom-network
docker run --net=custom-network --ip="10.10.10.10" --name=web-fixed custom-nginx
```

| | Bridge défaut | Réseau custom |
|---|---|---|
| DNS par nom | ❌ | ✅ |
| Isolation | ❌ | ✅ |
| Subnet personnalisable | ❌ | ✅ |

---

## 4. Docker Compose

Décrit toute une infrastructure dans un seul fichier YAML.
> ⚠️ Indentation = **espaces uniquement**.

```yaml
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx
    ports:
      - 80:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
  web2:
    image: custom-nginx
    ports:
      - 81:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
volumes:
  web-volume:
networks:
  my-net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.1.0/24
```

```bash
docker-compose up -d        # Lancer
docker-compose down         # Arrêter + supprimer
docker-compose down -v      # + supprimer les volumes
docker-compose ps / logs    # État / logs
```
> Objets préfixés par `name` : `tp2-web1-1`, `tp2-my-net`, etc.

---

## 5. Exercices

### 5.1 Infra multi-containers
```yaml
version: "3"
name: exo1
services:
  containerA:
    image: custom-nginx
    volumes:
      - Volume1:/app
      - /src:/src           # Bind Mount vers /src hôte
    networks:
      - Reseau1
  containerB:
    image: custom-nginx
    volumes:
      - Volume1:/app1
      - Volume2:/app2
    networks:
      - Reseau1
      - Reseau2
  containerC:
    image: custom-nginx
    volumes:
      - Volume2:/app
    networks:
      - Reseau2
volumes:
  Volume1:
  Volume2:
networks:
  Reseau1:
    driver: bridge
  Reseau2:
    driver: bridge
```
```bash
# Validation :
docker exec -it exo1-containerA-1 ping exo1-containerB-1   # ✅
docker exec -it exo1-containerC-1 ping exo1-containerB-1   # ✅
docker exec -it exo1-containerA-1 ping exo1-containerC-1   # ❌ pas de réseau commun
```

### 5.2 Exemple cours (web + DB)
```yaml
version: "3"
name: app-web-exemple
services:
  web:
    image: nginx
    ports:
      - 3000:80
    networks:
      - net
    volumes:
      - ./src:/app          # Bind Mount
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql   # Volume Docker
    networks:
      - net
    environment:
      - MYSQL_ROOT_PASSWORD=my-secure-pwd
volumes:
  db-data:
networks:
  net:
```
```bash
docker-compose up -d
curl http://localhost:3000
docker exec -it app-web-exemple-db-1 mysql -uroot -pmy-secure-pwd
```