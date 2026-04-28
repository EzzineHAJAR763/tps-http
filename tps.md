# Chapitre 6 : Le Protocole HTTP — Correction des Travaux Pratiques

---

## TP 1 : Exploration avec les DevTools

### 1.2 — Questions sur la requête `httpbin.org/get`

**Code de statut :** `200 OK`

**Headers de requête envoyés (exemples typiques) :**
- `Host: httpbin.org`
- `User-Agent: Mozilla/5.0 ...`
- `Accept: text/html,application/xhtml+xml,...`
- `Accept-Encoding: gzip, deflate, br`
- `Accept-Language: fr-FR,fr;q=0.9`
- `Connection: keep-alive`

**Content-Type de la réponse :** `application/json`

---

### 1.4 — Tableau des codes de statut

| URL | Méthode | Code | Content-Type |
|-----|---------|------|--------------|
| httpbin.org/get | GET | 200 | application/json |
| httpbin.org/post | POST | 200 | application/json |
| httpbin.org/status/201 | GET | 201 | text/html; charset=utf-8 |

> **Notes :**
> - `httpbin.org/redirect/3` retourne d'abord un `302 Found`, puis suit 3 redirections avant d'arriver sur une réponse `200`.
> - `httpbin.org/status/404` : `404 Not Found`
> - `httpbin.org/status/500` : `500 Internal Server Error`

---

## TP 2 : Maitrise de cURL

### 2.1 — Différence entre `-i` et `-v`

| Option | Comportement |
|--------|-------------|
| `-i` | Affiche uniquement les **headers de réponse** suivis du corps |
| `-v` | Mode **verbose** : affiche tout — la connexion TCP, les headers de requête ET de réponse, et le corps |

> `-i` est utile pour inspecter rapidement les headers de réponse. `-v` est utile pour déboguer une requête en détail (connexion TLS, headers envoyés, etc.).

---

### 2.5 — Exercice avancé : commande cURL complète

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Custom-Header: MonHeader" \
  -d '{"action": "test", "value": 42}' \
  -i \
  https://httpbin.org/post
```

**Explication de chaque option :**
- `-X POST` : définit la méthode HTTP
- `-H "Content-Type: application/json"` : indique le format du body
- `-H "X-Custom-Header: MonHeader"` : header personnalisé
- `-d '{...}'` : body JSON de la requête
- `-i` : affiche les headers de la réponse

---

## TP 3 : API REST avec JavaScript

### Exercice pratique — `fetchWithRetry`

```javascript
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  let lastError;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);

      if (response.status >= 500 && response.status < 600) {
        lastError = new Error(`Erreur serveur : HTTP ${response.status}`);

        if (attempt < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 1000));
        }
        continue;
      }

      return response;

    } catch (networkError) {
      lastError = networkError;

      if (attempt < maxRetries) {
        await new Promise(resolve => setTimeout(resolve, 1000));
      }
    }
  }

  throw lastError;
}

fetchWithRetry('https://jsonplaceholder.typicode.com/posts/1', {}, 3)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err.message));
```

---

## TP 4 : Analyse des Headers de Sécurité

### Tableau d'analyse des sites

| Site | HSTS | X-Frame-Options | CSP | Note |
|------|------|-----------------|-----|------|
| github.com | `max-age=31536000; includeSubdomains; preload` | `deny` | Présent et strict | A+ |
| google.com | `max-age=31536000` | `SAMEORIGIN` | Partiel | B+ |
| example.com | Absent | Absent | Absent | F |

> **Commande pour vérifier les headers d'un site :**
> ```bash
> curl -s -D - https://github.com -o /dev/null | grep -i "strict\|x-frame\|x-content\|content-security\|referrer"
> ```

---

## TP 5 : Cache HTTP

### Exercice — Configuration des headers de cache par type de fichier

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Demo Cache HTTP</title>
  <link rel="stylesheet" href="style.v2.css">
</head>
<body>
  <h1>Demo Cache</h1>
  <img src="image.png" alt="Demo">
  <script src="app.v3.js"></script>
</body>
</html>
```

**Configuration serveur recommandée :**

| Type de fichier | Header `Cache-Control` recommandé | Raison |
|----------------|----------------------------------|--------|
| Images (`.png`, `.jpg`) | `max-age=31536000, immutable` | Rarement modifiées, URL versionnée |
| CSS (`.css`) | `max-age=31536000, immutable` | Versionnée dans le nom de fichier |
| JS (`.js`) | `max-age=31536000, immutable` | Versionnée dans le nom de fichier |
| HTML (`.html`) | `no-cache` | Toujours revérifier auprès du serveur |

> **Bonne pratique :** utiliser le **cache-busting** via des noms de fichiers versionnés (`style.v2.css`) pour pouvoir utiliser des durées de cache très longues tout en garantissant la fraîcheur.

---

## Exercices Récapitulatifs

### Exercice 1 : Client HTTP minimaliste

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Client HTTP</title>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 2rem auto; padding: 0 1rem; }
    textarea, input, select { width: 100%; margin-bottom: 0.5rem; padding: 0.4rem; box-sizing: border-box; }
    pre { background: #f4f4f4; padding: 1rem; overflow: auto; white-space: pre-wrap; }
    button { padding: 0.5rem 1.5rem; cursor: pointer; }
  </style>
</head>
<body>
  <h2>Client HTTP Minimaliste</h2>

  <label>URL</label>
  <input type="text" id="url" value="https://jsonplaceholder.typicode.com/posts/1">

  <label>Méthode</label>
  <select id="method">
    <option>GET</option>
    <option>POST</option>
    <option>PUT</option>
    <option>DELETE</option>
  </select>

  <label>Body (JSON, pour POST/PUT)</label>
  <textarea id="body" rows="4">{"title": "test", "body": "contenu", "userId": 1}</textarea>

  <button onclick="sendRequest()">Envoyer la requête</button>

  <h3>Résultat</h3>
  <pre id="result">En attente...</pre>

  <script>
    async function sendRequest() {
      const url = document.getElementById('url').value;
      const method = document.getElementById('method').value;
      const bodyText = document.getElementById('body').value;
      const resultEl = document.getElementById('result');

      const options = { method, headers: {} };

      if (['POST', 'PUT'].includes(method) && bodyText.trim()) {
        options.headers['Content-Type'] = 'application/json';
        options.body = bodyText;
      }

      try {
        const response = await fetch(url, options);

        const headers = {};
        response.headers.forEach((value, key) => headers[key] = value);

        const bodyData = await response.text();
        let parsedBody;
        try { parsedBody = JSON.parse(bodyData); } catch { parsedBody = bodyData; }

        resultEl.textContent = JSON.stringify({
          status: response.status,
          statusText: response.statusText,
          headers,
          body: parsedBody
        }, null, 2);

      } catch (err) {
        resultEl.textContent = `Erreur : ${err.message}`;
      }
    }
  </script>
</body>
</html>
```

---

### Exercice 2 : Questions théoriques

**1. Différence entre `no-cache` et `no-store`**

| Directive | Comportement |
|-----------|-------------|
| `no-cache` | Le navigateur peut stocker la réponse en cache, mais doit toujours revalider auprès du serveur avant de l'utiliser (via ETag / Last-Modified). Si le serveur répond `304 Not Modified`, la version en cache est utilisée. |
| `no-store` | Le navigateur ne doit jamais stocker la réponse, ni dans le cache disque ni en mémoire. Utilisé pour des données sensibles. |

> `no-cache` = mise en cache autorisée mais revalidation obligatoire. `no-store` = aucun stockage.

---

**2. Pourquoi POST n'est-il pas idempotent ?**

Une méthode est **idempotente** si l'exécuter plusieurs fois produit le même résultat que l'exécuter une seule fois.

`POST` n'est pas idempotent car chaque appel crée une nouvelle ressource. Par exemple, envoyer deux fois `POST /posts` avec le même body créera deux articles distincts avec des IDs différents.

À l'inverse, `PUT /posts/5` est idempotent : peu importe combien de fois on l'appelle, la ressource `/posts/5` aura toujours le même état final.

---

**3. Que se passe-t-il si le serveur renvoie un `301` ?**

Un `301 Moved Permanently` indique que la ressource a été déplacée définitivement vers une nouvelle URL fournie dans le header `Location`.

- Le navigateur redirige automatiquement vers la nouvelle URL.
- Il mémorise cette redirection dans son cache, les prochaines requêtes iront directement à la nouvelle URL.
- Les moteurs de recherche transfèrent le PageRank vers la nouvelle URL.

---

**4. À quoi sert le header `Origin` ?**

Le header `Origin` est envoyé automatiquement par le navigateur lors d'une requête cross-origin (CORS) ou d'une soumission de formulaire. Il indique l'origine de la page qui effectue la requête (protocole + domaine + port).

```
Origin: https://monsite.com
```

Le serveur l'utilise pour décider s'il autorise ou non la requête (via `Access-Control-Allow-Origin`). Il permet de se protéger contre les attaques CSRF en vérifiant que la requête provient d'une origine légitime.

---

**5. Pourquoi utiliser `HttpOnly` sur les cookies de session ?**

L'attribut `HttpOnly` sur un cookie empêche son accès via JavaScript (`document.cookie`).

Sans `HttpOnly`, si un attaquant injecte du code JavaScript malveillant sur la page (attaque XSS), il peut lire le cookie de session et l'utiliser pour usurper l'identité de l'utilisateur.

Avec `HttpOnly`, le cookie est uniquement transmis dans les headers HTTP et n'est jamais accessible depuis le code JS côté client, ce qui neutralise ce vecteur d'attaque.

```
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict
```

---

