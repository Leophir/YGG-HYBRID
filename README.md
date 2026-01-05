# YGG Hybrid Indexer pour Prowlarr

> Bypass de la nouvelle protection YGG (signature par torrent) pour Prowlarr/Sonarr/Radarr

## Important : Limitations de cette approche

Depuis janvier 2025, **la solution cookie-based ne fonctionne plus de maniere fiable** a cause du TLS fingerprinting de Cloudflare.

### Le probleme technique

Le cookie `cf_clearance` est cryptographiquement lie a :
- Ton adresse IP
- Le **TLS fingerprint** de ton navigateur (JA3/JA4)

Prowlarr utilise un client HTTP .NET qui a un fingerprint TLS **different** de ton navigateur. Meme avec les bons cookies, Cloudflare detecte la difference et bloque la requete.

### Solution recommandee : Jackett

**Jackett** integre nativement le support YGG avec FlareSolverr et gere correctement l'authentification.

```
Prowlarr --> Jackett (Torznab) --> YGG
                |
                v
           FlareSolverr (bypass Cloudflare)
```

#### Configuration Jackett + Prowlarr

1. **Installer Jackett** avec FlareSolverr
2. **Configurer l'indexeur YGG** dans Jackett (yggtorrent-turbo)
3. **Ajouter Jackett dans Prowlarr** comme indexeur Torznab :
   - URL: `http://IP:9117/api/v2.0/indexers/yggtorrent-turbo/results/torznab/`
   - API Key: (depuis Jackett)

---

## Prerequis

**Cet indexeur necessite un compte YGG avec le statut Turbo.**

Le statut Turbo s'obtient de 2 manieres :
- Via un bon ratio (upload eleve)
- Via un abonnement payant

### Pourquoi ?

Sans Turbo, YGG impose des restrictions qui rendent l'automatisation impossible :
- 30 secondes d'attente par telechargement
- Limite de 5 torrents par jour
- Token temporaire requis (genere par JavaScript)

---

## Le probleme (historique)

Depuis **fin decembre 2025**, YGG a mis en place une **signature individuelle** sur chaque torrent telecharge.

### Avant (ca marchait)
```
announce_sig=abc123def456789abc123def456789abc123def4
```

### Maintenant (via API/Prowlarr)
```
announce_sig=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa  (invalide)
```

### Consequences
- Les torrents recuperes via YggAPI ont une signature **invalide**
- Le tracker **refuse la connexion** -> le telechargement ne demarre pas
- Les torrents telecharges **manuellement** depuis le site fonctionnent

---

## L'approche Hybride (experimentale)

Cette approche combine :
- **Recherche** via YggAPI (`yggapi.eu`) - rapide, pas de CloudFlare
- **Download** via YGG direct (`yggtorrent.org`) - signature valide

### Limitations connues

| Probleme | Impact |
|----------|--------|
| TLS fingerprinting | Le cookie `cf_clearance` ne fonctionne pas avec le client HTTP de Prowlarr |
| Session binding | YGG lie les sessions au fingerprint du navigateur |
| Cookie expiration | `cf_clearance` expire toutes les ~15 minutes |

### Si tu veux quand meme essayer

Le fichier `ygghybrid.yml` est fourni pour experimentation. Tu devras :
1. Extraire les cookies depuis ton navigateur
2. Les mettre a jour frequemment (toutes les 15 min)
3. Accepter que ca ne fonctionnera probablement pas

---

## Architecture recommandee

### Ce qui a besoin du VPN
Seuls les **clients torrent** font du P2P et necessitent un VPN :
- qBittorrent
- Deluge
- Transmission

### Ce qui n'a PAS besoin du VPN
Les *arr apps font juste de la gestion/recherche :
- Prowlarr (recherche + recup .torrent)
- Sonarr (gestion series)
- Radarr (gestion films)
- Jackett (indexeur)

### Schema

```
                      SANS VPN (IP publique)

  +---------+    +---------+    +---------+    +---------+
  | Prowlarr|    | Sonarr  |    | Radarr  |    | Jackett |
  +---------+    +---------+    +---------+    +---------+
       |                                            |
       v (envoie .torrent)                          |
-----------------------------------------------     |
                                                    |
                      AVEC VPN (Gluetun)            v
                                              FlareSolverr
  +-------------+    +---------+
  | qBittorrent |    | Deluge  |
  +-------------+    +---------+
         |
         v (P2P via VPN)
```

---

## Installation de la solution Jackett (recommandee)

### Docker Compose pour Jackett + FlareSolverr

```yaml
services:
  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      - LOG_LEVEL=info
      - TZ=Europe/Paris
    ports:
      - 8191:8191
    restart: unless-stopped

  jackett:
    image: lscr.io/linuxserver/jackett:latest
    container_name: jackett
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Paris
    volumes:
      - ./config:/config
    ports:
      - 9117:9117
    restart: unless-stopped
```

### Configuration Jackett

1. Acceder a Jackett : `http://IP:9117`
2. Configurer FlareSolverr : Settings -> FlareSolverr API URL: `http://flaresolverr:8191`
3. Ajouter l'indexeur `yggtorrent-turbo`
4. Entrer tes identifiants YGG

### Configuration Prowlarr

1. Settings -> Indexers -> Add
2. Choisir "Torznab"
3. Configurer :
   - Name: `YGG (Jackett)`
   - URL: `http://IP:9117/api/v2.0/indexers/yggtorrent-turbo/results/torznab/`
   - API Key: (copier depuis Jackett)
4. Test et Save

---

## Installation de l'indexeur Hybride (experimental)

Si tu veux quand meme essayer l'approche cookie :

### Etape 1 : Copier l'indexeur

```bash
docker cp ygghybrid.yml prowlarr:/config/Definitions/Custom/ygghybrid.yml
docker restart prowlarr
```

### Etape 2 : Recuperer les cookies

1. Ouvre Chrome (pas Edge, il ne montre pas tous les cookies)
2. Va sur https://www.yggtorrent.org et connecte-toi
3. F12 -> Application -> Cookies -> www.yggtorrent.org
4. Copie :
   - `ygg_`
   - `cf_clearance`

### Etape 3 : Configurer l'indexeur

1. Prowlarr -> Settings -> Indexers
2. Add Indexer -> YGG Hybrid
3. Remplis les cookies et User-Agent

### Etape 4 : Tester

```bash
docker exec prowlarr curl 'https://www.yggtorrent.org/engine/download_torrent?id=1282618' \
  -H 'user-agent: TON_USER_AGENT' \
  -b 'ygg_=TON_YGG; cf_clearance=TON_CF' \
  -o /tmp/test.torrent && head -c 200 /tmp/test.torrent
```

Si tu vois `Just a moment...` -> les cookies ne fonctionnent pas (TLS fingerprint).

---

## Erreurs courantes

### "Just a moment..." / CloudFlare bloque

| Cause | Solution |
|-------|----------|
| TLS fingerprinting | Utiliser Jackett (recommande) |
| IP differente (IPv6 vs IPv4) | Desactive IPv6 |
| Cookies expires | Regenere les cookies |

### Signature invalide (aaaa...)

Le torrent se telecharge mais qBittorrent affiche "Tracker non joignable".

**Solution :** Utiliser Jackett qui gere correctement l'authentification.

---

## FAQ

### Q: Pourquoi pas juste FlareSolverr avec Prowlarr ?

Prowlarr ne supporte FlareSolverr que pour la **recherche**, pas pour le **telechargement** des fichiers .torrent. Jackett gere les deux.

### Q: Les cookies durent combien de temps ?

Le `cf_clearance` expire toutes les ~15 minutes. C'est pourquoi l'approche cookie n'est pas viable.

### Q: Ca marche avec Jackett ?

**Oui !** Jackett est la solution recommandee. Il gere nativement YGG avec FlareSolverr.

---

## Fichiers

- `ygghybrid.yml` - L'indexeur hybride (experimental)
- `README.md` - Ce guide

---

## Credits

- [YggAPI](https://yggapi.eu/) - API non-officielle pour la recherche
- [Jackett](https://github.com/Jackett/Jackett) - Solution recommandee
- [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) - Bypass Cloudflare
