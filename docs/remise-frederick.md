# Ton site : où se trouve chaque morceau

Frédérick, ce document te dit où vit ton site, à qui appartient chaque partie et quoi faire en premier. Tous les comptes sont à ton nom : tu es le propriétaire. Aucun mot de passe n'est écrit ici, et ne mets jamais de mot de passe dans ce document.

Pour modifier le contenu au quotidien (projets, textes, vidéos), voir le [guide d'utilisation](guide-frederick.md).

## Les adresses

| Quoi | Adresse |
| --- | --- |
| Le site (test, caché de Google) | https://frederick-breton.vercel.app |
| L'administration (Payload) | https://frederick-breton.vercel.app/admin |
| Le site final, au lancement | https://frederickbreton.com |

## Les morceaux du site

| Morceau | Rôle | Service | Compte | Coût actuel |
| --- | --- | --- | --- | --- |
| Le code | Les pages, le design, les fonctions | GitHub : https://github.com/FredBreton/Portfolio-DOP | Toi (FredBreton). Alexis y collabore. | Gratuit |
| L'hébergement | Fait tourner le site | Vercel : https://vercel.com/frederick-breton/frederick-breton | Toi (fredbreton1354) | Gratuit (forfait Hobby) |
| La base de données | Les textes, projets, messages reçus | Neon, ouvert depuis Vercel : projet, puis Storage, puis Open in Neon | Toi, par Vercel | Gratuit |
| Les images et vidéos | Les fichiers envoyés dans l'admin | Cloudflare R2, espace `frederick-breton-media` : https://dash.cloudflare.com | Toi | Gratuit jusqu'à 10 Go, puis environ 0,015 $ US par Go par mois |
| Le nom de domaine | frederickbreton.com et tes courriels du domaine | Sicay (sicay.net), ton fournisseur actuel | Toi | Ton abonnement actuel |

Le dépôt GitHub est public : tout le monde peut lire le code, mais pas tes données ni tes clés, qui restent dans Vercel.

## À faire la première fois

1. **Activer la double vérification** (code par téléphone) sur GitHub, Vercel et Cloudflare. C'est la meilleure protection de ton site.
2. **Ton compte Payload :** quand l'envoi de courriels du site sera branché, Alexis te crée un compte et tu choisis ton mot de passe avec « Mot de passe oublié ». Sinon, il te donne un mot de passe temporaire, à changer dans ton profil (en bas à gauche de l'admin) dès ta première connexion.
3. **Vérifier qui a accès :**
   - Payload : menu Utilisateurs. Chaque personne a son propre compte.
   - GitHub : dépôt, puis Settings, puis Collaborators.
   - Vercel : l'ordinateur d'Alexis peut mettre le site en ligne avec ton compte. Pour retirer cet accès un jour : Vercel, Account Settings, puis Tokens, puis supprimer le jeton de l'outil Vercel CLI.

## Comment le site se met à jour

- **Tes modifications dans Payload** apparaissent sur le site tout de suite, sans rien d'autre à faire.
- **Les changements de code** (design, nouvelles fonctions) passent par GitHub. Chaque envoi sur la branche `main` met le site en ligne automatiquement dans Vercel. La branche `construction` sert aux travaux en cours.
- **Si une mise en ligne casse quelque chose :** Vercel, projet, onglet Deployments. Sur une version précédente qui marchait, clique sur **⋯** puis **Promote to Production** pour revenir en arrière en une minute.

## Réglages secrets (dans Vercel)

Ils se trouvent dans Vercel, projet, Settings, Environment Variables. Ce sont des clés : on ne les copie nulle part ailleurs.

| Nom | Sert à |
| --- | --- |
| `DATABASE_URL` | Relier le site à la base Neon (créé par Neon) |
| `PAYLOAD_SECRET` | Protéger les connexions à l'admin |
| `SITE_URL`, `SITE_INDEXABLE` | L'adresse du site; `false` cache le site de Google jusqu'au lancement |
| `S3_…` | Relier le site au stockage des images (R2). Les deux clés viennent d'un jeton Cloudflare nommé `site-frederick-breton`, limité à l'espace `frederick-breton-media` |
| `SMTP_…` | Envoyer les messages du formulaire dans ta boîte courriel, par Brevo. `SMTP_PASSWORD` est une clé Brevo nommée `site-frederick-breton` |
| `CRON_SECRET` | Empêche quiconque d'autre que Vercel de déclencher le courriel mensuel |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` | La protection anti-robots du formulaire (Cloudflare Turnstile) |

## Le stockage des images (Cloudflare R2)

- Les images et vidéos envoyées dans l'admin vont dans l'espace `frederick-breton-media`. Elles sont servies par une adresse publique en `.r2.dev`.
- Dans l'espace, onglet Settings, la règle **CORS** autorise seulement l'adresse du site, écrite sans `/` à la fin. Au lancement, ajoute `https://frederickbreton.com` à cette règle, sinon les envois d'images échoueront.
- Si une clé fuit : Cloudflare, R2, Manage API tokens, supprime le jeton, crée-en un nouveau avec les mêmes réglages, puis remplace les deux clés `S3_ACCESS_KEY_ID` et `S3_SECRET_ACCESS_KEY` dans Vercel et refais une mise en ligne.

## Les courriels du formulaire (Brevo)

- Les messages du formulaire partent par Brevo (https://app.brevo.com, gratuit jusqu'à 300 courriels par jour), depuis ton Gmail, vers l'adresse choisie dans Réglages de l'admin.
- Chaque message est aussi gardé dans l'admin, menu **Messages**, même si le courriel n'est pas parti.
- Le 1er janvier, mars, mai, juillet, septembre et novembre, le site t'envoie un courriel « Le formulaire de ton site fonctionne ». Il garde la clé active. **Si tu ne le reçois pas**, la clé a sans doute expiré.
- **La clé expire** à sa date de fin, ou après 90 jours sans aucun envoi. Si les courriels n'arrivent plus : Brevo, Settings, SMTP & API, onglet SMTP, **Generate a new SMTP key**, puis remplace `SMTP_PASSWORD` dans Vercel et refais une mise en ligne (Deployments, ⋯, Redeploy).
- Au lancement, authentifie le domaine dans Brevo (4 lignes à ajouter chez Sicay) et passe à une adresse du domaine, pour éviter les indésirables.

## Avant le lancement

Dans l'ordre. Coche au fur et à mesure.

### 1. Le contenu (Frédérick)

- [ ] Les stills de chaque film : 6 à 12 images par film (voir le [guide d'utilisation](guide-frederick.md)).
- [ ] Un portrait de toi.
- [ ] Ton texte de présentation, relu en français et en anglais.
- [ ] L'accord des productions pour montrer chaque image et vidéo sur le site.
- [ ] Ton lien IMDb.

### 2. L'hébergement

- [ ] Choisir l'hébergement final. Le forfait gratuit de Vercel est réservé à un usage non commercial; un site qui vend des services devrait passer à Vercel Pro (environ 20 $ US par mois) ou aller ailleurs.

### 3. Le nom de domaine (chez Sicay)

- [ ] Avant de toucher quoi que ce soit, noter les réglages actuels et demander à Sicay comment garder tes courriels du domaine. Aujourd'hui : serveurs de noms `ns3.sicay.net` et `ns4.sicay.net`, courriels (MX) vers `frederickbreton.com`, ligne SPF `v=spf1 +a +mx +ip4:51.161.116.198 +ip4:167.114.100.166 ~all`.
- [ ] Ajouter le domaine dans Vercel (projet, Settings, Domains), puis entrer chez Sicay les lignes que Vercel indique. Ne changer que les lignes du site, jamais celles des courriels (MX).
- [ ] Vérifier que les courriels @frederickbreton.com arrivent toujours.

### 4. Les réglages du site

- [ ] Cloudflare R2, espace `frederick-breton-media`, Settings, CORS : ajouter `https://frederickbreton.com` (sans `/` à la fin).
- [ ] Vercel, Environment Variables : `SITE_URL` = `https://frederickbreton.com`.
- [ ] Vercel : `SITE_INDEXABLE` = `true`, pour que Google trouve le site.
- [ ] Refaire une mise en ligne (Deployments, ⋯, Redeploy) pour appliquer ces réglages.
- [ ] Inscrire le site dans Google Search Console (https://search.google.com/search-console) et y envoyer le plan du site : `https://frederickbreton.com/sitemap.xml`.

### 5. Les courriels du formulaire (Brevo)

- [ ] Brevo, Settings, Senders, Domains : authentifier `frederickbreton.com`. Ajouter chez Sicay les 4 lignes que Brevo affiche. Au moment de la préparation, c'étaient :
  - TXT `@` : le code `brevo-code:…` affiché par Brevo
  - CNAME `brevo1._domainkey` → `b1.frederickbreton-com.dkim.brevo.com`
  - CNAME `brevo2._domainkey` → `b2.frederickbreton-com.dkim.brevo.com`
  - TXT `_dmarc` : `v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com`
- [ ] Ajouter un expéditeur @frederickbreton.com dans Brevo, puis remplacer `SMTP_FROM` dans Vercel par cette adresse et refaire une mise en ligne.
- [ ] Envoyer un message test depuis la page Contact et vérifier qu'il arrive (pas dans les indésirables).

### 6. La vérification finale

- [ ] Ouvrir le site sur ordinateur et téléphone, en français et en anglais.
- [ ] Partager un lien sur Facebook ou LinkedIn pour vérifier l'aperçu (image et titre).
- [ ] Envoyer une image dans l'admin pour vérifier le stockage.
