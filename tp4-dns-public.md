# TP4 — Serveur DNS autoritaire + DNSSEC

---

## 1. Lancer et tester le container Bind9 par défaut

```bash
docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  internetsystemsconsortium/bind9:9.18

dig @localhost www.google.com
# → Par défaut Bind fonctionne en résolveur récursif (répond aux requêtes externes)
# Ce n'est PAS ce qu'on veut → on va le reconfigurer en mode autoritaire
```

---

## 2. Configurer Bind en mode autoritaire — `named.conf` + fichier de zone

**`named.conf` :**
```
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };        # Accepte requêtes depuis tout Internet
  allow-query-cache { none; }; # Désactive le cache
  recursion no;                # Interdit la récursion
};

zone "lx-y.ephec-ti.be." {
  type master;
  file "/etc/bind/lx-y.zone";
  allow-transfer { none; };    # Pas de transfert de zone (pas de secondaire)
};
```

> Pourquoi interdire la récursion ? → On ne veut pas être un résolveur public (risque d'abus, amplification DNS).  
> Zone inverse ? → Non, car on ne gère pas le bloc d'IPs (c'est OVH qui gère le reverse DNS).

**Fichier de zone `lx-y.zone` :**
```
$TTL 86400
@   IN  SOA  ns.lx-y.ephec-ti.be. admin.lx-y.ephec-ti.be. (
        2024010101 ; serial — à incrémenter à chaque modif !
        3600       ; refresh
        900        ; retry
        604800     ; expire
        86400 )    ; minimum TTL

@       IN  NS   ns.lx-y.ephec-ti.be.
ns      IN  A    <IP_du_VPS>
www     IN  A    <IP_du_VPS>
mail    IN  A    <IP_du_VPS>
```

> ⚠️ Incrémenter le **serial** à chaque modification du fichier de zone !

---

## 3. Monter les configs et valider le serveur autoritaire

```bash
docker stop dns && docker rm dns

docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  --mount type=bind,source=$(pwd)/named.conf,target=/etc/bind/named.conf \
  --mount type=bind,source=$(pwd)/lx-y.zone,target=/etc/bind/lx-y.zone \
  internetsystemsconsortium/bind9:9.18
```

**Validation :**
```bash
dig @localhost www.google.com
# → Ne répond plus (récursion désactivée) ✅

dig @localhost www.lx-y.ephec-ti.be
# → Retourne l'IP configurée dans le fichier de zone ✅
```

**Dépannage si ça ne marche pas :**
```bash
netstat -tlnp | grep 53                        # Vérifier le mapping des ports
docker exec -it dns /bin/bash
  named-checkconf /etc/bind/named.conf         # Vérifier la syntaxe de named.conf
  named-checkzone lx-y.ephec-ti.be lx-y.zone  # Vérifier la syntaxe du fichier de zone
  named -g -u bind                             # Lancer Bind manuellement pour voir les logs
docker logs dns                                # Logs du container
```

---

## 4. Construire l'image Docker avec la config figée

```dockerfile
FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD lx-y.zone /etc/bind/lx-y.zone
RUN chown -R bind:bind /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

> L'option `-g` redirige les logs vers stderr → Docker peut les collecter avec `docker logs dns`.

```bash
docker build -t mon-bind9 .
docker run -d --name=dns -p 53:53/udp -p 53:53/tcp mon-bind9
dig @localhost www.lx-y.ephec-ti.be   # ✅
```

---

## 5. Délégation de zone — envoyer NS + Glue Record au parent

Envoyer ces deux RR au prof par mail pour qu'il les ajoute dans la zone parente `ephec-ti.be` :

```
lx-y    IN  NS  ns.lx-y.ephec-ti.be.
ns.lx-y IN  A   <IP_du_VPS>
```

**Vérifier que la délégation a été faite :**
```bash
dig @ns110.ovh.net lx-y.ephec-ti.be
# → Doit retourner le NS record et le Glue Record ✅

ping www.lx-y.ephec-ti.be
# → Doit résoudre depuis n'importe quelle machine ✅
```

---

## 6. Valider la zone avec Zonemaster

Aller sur **https://zonemaster.net** → tester `lx-y.ephec-ti.be`.  
Zonemaster vérifie : cohérence des NS, SOA valide, TTL, accessibilité du serveur, etc.

---

## 7. Activer DNSSEC dans la zone

Ajouter dans le bloc `zone` du `named.conf` :

```
zone "lx-y.ephec-ti.be." {
  type master;
  file "/etc/bind/lx-y.zone";
  allow-transfer { none; };
  inline-signing yes;     # Signatures dans un fichier séparé (.signed)
  dnssec-policy default;  # Politique par défaut (algo, durée de vie des clés...)
};
```

> ⚠️ Le répertoire du fichier de zone doit être **accessible en écriture** par Bind pour stocker `lx-y.zone.signed`.

```bash
# Rebuild + restart :
docker build -t mon-bind9 . && docker stop dns && docker rm dns
docker run -d --name=dns -p 53:53/udp -p 53:53/tcp mon-bind9

dig @localhost www.lx-y.ephec-ti.be +dnssec
# → Doit retourner un RRSIG en plus du record A ✅
```

---

## 8. Générer le DS Record et tester DNSSEC

**Générer le DS Record depuis la clé KSK :**
```bash
docker exec -it dns /bin/bash
ls /var/cache/bind/       # Repérer le fichier K<zone>.+XXX+XXXXX.key (KSK)
dnssec-dsfromkey K<zone>.+XXX+XXXXX.key
# → Copier le DS record obtenu → à transmettre au prof / noter dans le wiki
```

**Tester DNSSEC avec dig :**
```bash
# Vérifier que le RR www est signé (RRSIG présent) :
dig @localhost www.lx-y.ephec-ti.be +dnssec

# Flag "ad" dans la réponse = validation DNSSEC réussie ✅
# Récupérer la clé publique de la zone :
dig @localhost lx-y.ephec-ti.be DNSKEY

# Vérifier la chaîne de confiance depuis la racine :
dig @localhost lx-y.ephec-ti.be DS
```

**Tester avec delv :**
```bash
delv @localhost www.lx-y.ephec-ti.be
# → "; fully validated" = tout est bon ✅
```

**Outils en ligne :**
- https://dnssec-analyzer.verisignlabs.com/
- https://dnsviz.net

> Note : le DS record dans la zone parente sera absent (prof ne peut pas l'ajouter chez OVH) → erreur attendue sur les outils, tout le reste doit être vert.

**Instruction Bind pour activer/désactiver la validation DNSSEC sur un résolveur :**
```
dnssec-validation yes;   # ou "auto" (utilise les clés de confiance par défaut)
dnssec-validation no;    # Désactive la validation
```