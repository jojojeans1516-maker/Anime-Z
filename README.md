# AnimeZone

Application Next.js 14 + TypeScript + Tailwind + Supabase pour regarder des animés **diffusés légalement**.

## Ce qui est légal, et d'où viennent les données

| Besoin | Source | Remarque |
|---|---|---|
| Titre, image, synopsis, genres, année, nb d'épisodes, note, statut | **Jikan** (API non officielle de MyAnimeList) | Métadonnées seulement. **Aucun droit ni vidéo.** |
| Vidéos | Chaînes YouTube **officielles** des ayants droit (ex. Muse Asia, Ani-One Asia) ou contenus sous licence libre | Souvent limitées à certaines régions (Asie) ; l'intégration peut être restreinte par le titulaire. |
| Catalogue complet, DRM, tous pays | Contrat avec un détenteur de droits / distributeur | **Impossible sans contrat.** |

Pas de lien pirate, pas de contournement de paywall/DRM. Si rien n'est autorisé, l'app affiche
« Cet épisode n'est pas disponible légalement dans votre région. »

## Démo incluse (à lire !)

`supabase/seed.sql` ajoute **« Big Buck Bunny »** (Blender Foundation, CC-BY) via sa vidéo YouTube officielle.
**Ce n'est pas un animé** : c'est un contenu de démonstration pour prouver que le lecteur fonctionne.
Vérifiez l'ID sur la chaîne officielle « Blender ». Pour de vrais animés, ajoutez-les via `/admin`
avec l'ID d'une vidéo de la chaîne officielle du titulaire des droits.

## Architecture

```
src/lib/jikan.ts            1. catalogue (métadonnées)
src/lib/catalog.ts          cache catalogue en base (service role)
supabase: episodes          2. infos épisodes (sans video_ref côté client)
src/lib/providers/          3. URLs/lecteurs autorisés — résolution SERVEUR
  index.ts                  contrôle région + date, puis youtube | html5 | licensed
  licensed.ts               ← point de remplacement du fournisseur légal
supabase: profiles + Auth   4. comptes (mots de passe gérés par Supabase)
```

`video_ref` est protégé par un `GRANT` colonne : seul le serveur (service role) peut le lire.

## Lancer

1. Créez un projet sur supabase.com, exécutez `supabase/schema.sql` puis `supabase/seed.sql` dans le SQL Editor.
2. Auth > URL Configuration : Site URL `http://localhost:3000`, Redirect URLs `http://localhost:3000/auth/callback`.
3. `cp .env.example .env.local` et remplissez les clés (jamais commitées).
4. `npm install && npm run dev`
5. Inscrivez-vous, puis rendez-vous admin dans le SQL Editor :
   `update public.profiles set role='admin' where id=(select id from auth.users where email='vous@exemple.com');`

## Remplacer la vidéo officielle par un fournisseur légal

1. Obtenez un contrat et une API/SDK auprès du fournisseur.
2. Renseignez `LICENSED_PROVIDER_API_URL` / `LICENSED_PROVIDER_API_KEY` (Vercel > Environment Variables).
3. Adaptez `getPlayback()` dans `src/lib/providers/licensed.ts` au format réel de l'API (URL signée, token temporaire).
4. Dans `/admin`, créez les épisodes avec `player_type = licensed` et `video_ref = id d'asset du fournisseur`.
5. DRM (Widevine/FairPlay) : ajoutez Shaka Player ou le SDK du fournisseur dans `components/Player.tsx`
   (le serveur renverra aussi l'URL de licence DRM/token). HLS non-DRM est déjà géré via hls.js.

## Déployer sur Vercel

1. Poussez le dépôt sur GitHub, importez-le dans Vercel.
2. Ajoutez toutes les variables de `.env.example` (sauf `DEV_COUNTRY`), avec `NEXT_PUBLIC_SITE_URL` = votre domaine.
3. Ajoutez le domaine Vercel aux Redirect URLs de Supabase (`https://votre-domaine/auth/callback`).
4. Le pays est détecté via l'en-tête `x-vercel-ip-country`.

## Limites connues

- Code écrit sans pouvoir l'installer ni le compiler dans l'environnement de création : lancez `npm run build` et corrigez d'éventuelles erreurs de typage.
- Jikan est limité en débit (3 req/s) ; les pages sont mises en cache.
- Le blocage régional est appliqué côté serveur mais reste un contrôle d'application, pas un DRM.
