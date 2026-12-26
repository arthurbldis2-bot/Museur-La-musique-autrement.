<div align="center">

<img src="./docs/assets/banner.svg" alt="Museur — La musique, autrement." width="100%">

# Museur

### La musique, autrement.

**Application Android native de streaming musical** — catalogue réel YouTube Music, audio uniquement, recommandations intelligentes par artiste et par genre, paroles synchronisées, égaliseur et playlist automatique.

[![Version](https://img.shields.io/badge/version-1.3.5--beta1-FFD400?style=for-the-badge&logo=android&logoColor=000)](https://github.com/arthurbldis2-bot/Museur-La-musique-autrement./releases/tag/1.3.5-beta1)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=000)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?style=for-the-badge&logo=kotlin&logoColor=fff)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=fff)](https://developer.android.com/jetpack/compose)
[![Media3](https://img.shields.io/badge/Media3-ExoPlayer-FFD400?style=for-the-badge&logo=android&logoColor=000)](https://developer.android.com/media/media3)
[![Licence](https://img.shields.io/badge/d%C3%A9pendances-GPLv3-orange?style=for-the-badge)](./docs/PROVIDER.md)

**[Télécharger l'APK (release signée)](https://github.com/arthurbldis2-bot/Museur-La-musique-autrement./releases/tag/1.3.5-beta1)** · **[Code source](./app/src/main/java/com/museur/music)** · **[Intégration du provider](./docs/PROVIDER.md)**

</div>

---

## Sommaire

- [Pourquoi Museur](#pourquoi-museur)
- [Fonctionnalités](#fonctionnalités)
- [Recommandations façon YouTube Music](#recommandations-façon-youtube-music)
- [Audio uniquement, zéro vidéo](#audio-uniquement-zéro-vidéo)
- [Performances](#performances)
- [Installation](#installation)
- [Compiler depuis les sources](#compiler-depuis-les-sources)
- [Architecture](#architecture)
- [Stack technique](#stack-technique)
- [Tests](#tests)
- [Confidentialité](#confidentialité)
- [Limites connues](#limites-connues)
- [Licences et mentions](#licences-et-mentions)
- [Journal des versions](#journal-des-versions)

---

## Pourquoi Museur

Les applications de streaming musical se ressemblent toutes — et deviennent vite payantes, fermées, ou limitées. **Museur** propose une autre voie : un lecteur **100 % natif Android** (aucune WebView, aucun HTML), au design noir et jaune signature, qui lit le **catalogue réel de YouTube Music** avec un vrai moteur de recommandations construit autour de **vos artistes et de vos genres**, pas de titres « au nom similaire ».

- Aucun compte requis, aucune inscription, aucune donnée envoyée
- Écoute en arrière-plan, écran verrouillé et notifications multimédias complètes
- Une interface soignée digne des grandes applications — sans copier-coller servile

---

## Fonctionnalités

| Domaine | Ce que fait Museur |
| --- | --- |
| **Catalogue réel** | Recherche (titres, albums, artistes, playlists), accueil éditorial, pages album et artiste complètes, playlists YouTube Music |
| **Lecture audio** | Flux audio directs (~160 kbps Opus), lecture en arrière-plan, écran verrouillé, MediaSession (casque, Bluetooth, voiture), file d'attente éditable |
| **Recommandations** | « Pour toi », « Parce que tu écoutes… », « Nouveautés de tes artistes », rayons genre, artistes similaires officiels, ambiance du moment |
| **Playlist automatique** | « Mix automatique » régénéré selon votre profil + continuation automatique en fin de file |
| **Paroles synchronisées** | LRCLIB horodatées (ligne active centrée, tap pour sauter), repli sur les paroles YouTube Music |
| **Bibliothèque locale** | Favoris, playlists personnelles (créer, renommer, réordonner, supprimer), historique, statistiques d'écoute |
| **Lecteur complet** | Aléatoire, répétition (off/tout/un), curseur de progression avec buffer, mode disque vinyle, minutage de mise en veille, partage |
| **Audio soigné** | Égaliseur 5 bandes + presets + basses boost, branché sur la session audio du lecteur |
| **Actions partout** | Presse longue sur n'importe quel titre : favori, lire ensuite, file, plus de titres de l'artiste, playlist, partage |
| **Recherche** | Suggestions en direct, filtres par type, recherches récentes, grille « Parcourir par genre » |
| **Ambiances instantanées** | Focus, Sport, Chill, Soirée, Route, Nuit — un tap, Museur compose la séance |

---

## Recommandations façon YouTube Music

Museur construit **localement** un profil de goût à partir de vos écoutes et de vos favoris :

- **Artistes dominants** — chaque écoute est pondérée par sa récence (demi-vie ~3 semaines), chaque favori compte fortement
- **Genre deviné intelligemment** — par **artistes de référence** (Daft Punk → électro, Booba → rap, Aya Nakamura → afrobeat…) puis par mots-clés ; sans signal, Museur préfère un honnête « Découverte » à un genre inventé
- **Aucune donnée ne quitte l'appareil** pour le profil : seul le catalogue public est interrogé

L'accueil se compose alors comme celui de YouTube Music :

| Section | Source logique |
| --- | --- |
| **Sauts rapides** | Vos écoutes récentes et favoris, à portée de tap |
| **Ton Flow** | Votre mix du jour, régénéré à chaque évolution de votre profil |
| **Pour toi** | Discographies de vos artistes dominants + vos genres + un artiste similaire |
| **Parce que tu écoutes…** | La vraie discographie de votre artiste n°1 |
| **Nouveautés de tes artistes** | Leurs albums et singles récents |
| **Rayons genre** | Vos genres dominants, filtrés par cohérence de genre |
| **Artistes à découvrir** | Les artistes similaires officiels de YouTube Music |
| **Ambiance du moment** | Adapté à l'heure de la journée |

Au premier lancement, un sélecteur « Tes goûts, dès le départ » amorce le profil avant vos premières écoutes.

---

## Audio uniquement, zéro vidéo

Museur est une application **musicale** : les vidéos YouTube classiques (contenus générés utilisateurs, onglet « Vidéos ») et les **podcasts sont exclus partout** — recherche, accueil, albums, playlists, tops d'artistes, bibliothèque et recommandations.

Dans les rayons mixtes, les **titres purement audio (type ATV)** priment ; les clips officiels ne subsistent en recherche/accueil que lorsqu'aucun titre audio n'existe dans la section — pour ne jamais vider un album de ses morceaux officiels.

---

## Performances

La lecture se veut **quasi instantanée** :

- **Pré-résolution parallèle** des deux titres suivants pendant la lecture : le titre suivant démarre sans attente
- **Verrou par titre** dans le résolveur de flux : deux titres différents se résolvent en parallèle, sans file d'attente globale
- **Cookies préchauffés** dès le démarrage du service de lecture (et mécanisme anti-403 avec réessai automatique côté catalogue)
- **Images dimensionnées** à la taille réellement affichée (fini le décodage pleine taille des pochettes)
- **Statistiques de bibliothèque** calculées hors thread principal, débouncées et mémorisées ; classifieur de genres précompilé et mis en cache
- **Reprise automatique** sur les erreurs de flux transitoires (URL expirée, pré-roll, 403 ponctuel) : nouvelle résolution fraîche sans intervention

---

## Installation

### Depuis l'APK (le plus simple)

1. Téléchargez [`Museur-v1.3.5-beta1.apk`](https://github.com/arthurbldis2-bot/Museur-La-musique-autrement./releases/tag/1.3.5-beta1) sur votre téléphone
2. Ouvrez le fichier et autorisez l'installation depuis votre navigateur/fichiers si Android le demande
3. Lancez Museur — aucun compte, aucune connexion requise

> **Prérequis :** Android 8.0 (API 26) ou supérieur, connexion Internet pour le catalogue et les flux.

### Bon à savoir

- L'APK release est **signée** (même clé pour les mises à jour : vous pourrez installer les prochaines versions par-dessus)
- Vos favoris, playlists et historique sont stockés **localement** (base Room) et survivent aux mises à jour
- Une variante debug est aussi fournie : `Museur-v1.3.3-beta3-debug.apk`

---

## Compiler depuis les sources

**Prérequis :** JDK 17, Android SDK (plateforme 35, build-tools 35).

```bash
# Cloner puis entrer dans le projet
git clone <votre-url-depot> museur && cd museur

# Compiler l'APK debug (installable tel quel)
./gradlew :app:assembleDebug

# Compiler la release signée (minifiée, ~3,8 Mo)
./gradlew :app:assembleRelease
```

Sorties :

```
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/release/app-release.apk
```

**Signature release :** le projet référence `museur-release.keystore` (alias `museur`). Pour signer avec **votre** clé, placez votre keystore à la racine puis définissez les variables d'environnement `MUSEUR_STORE_PASSWORD` et `MUSEUR_KEY_PASSWORD` (voir `app/build.gradle.kts`, section `signingConfigs`).

Vérifier le `local.properties` (généré par Android Studio) pointe vers votre SDK :

```properties
sdk.dir=/chemin/vers/Android/Sdk
```

---

## Architecture

Architecture propre en couches, flux unidirectionnels (`StateFlow`), ViewModels par écran, injection explicite via un conteneur applicatif — aucun framework d'injection magique.

```mermaid
flowchart TD
    UI["UI Compose<br/>accueil · recherche · bibliothèque<br/>détails · lecteur · réglages"] --> VM["ViewModels<br/>états immuables"]
    VM --> REPO["Repositories<br/>musique · bibliothèque · paroles"]
    REPO --> API["YtMusicApi<br/>InnerTube WEB_REMIX<br/>cookies visiteur anti-403"]
    REPO --> DB["Room<br/>favoris · playlists · historique"]
    REPO --> PREF["DataStore<br/>réglages · genres · recherches"]
    VM --> CTRL["PlayerController<br/>MediaController partagé"]
    CTRL --> SVC["PlaybackService<br/>Media3 / ExoPlayer"]
    SVC --> RES["Résolveur direct multi-clients<br/>(façon yt-dlp) + repli extracteur<br/>cache parallèle par titre"]
    SVC --> EQ["EqualizerController<br/>effets audio plateforme"]
    ENG["RecommendationEngine<br/>profil artiste/genre"] --> VM
```

```
app/src/main/java/com/museur/music/
├── core/
│   ├── model/            Modèles métier (Track, Album, Artist, Playlist, Lyrics…)
│   ├── network/          InnerTube, extraction audio, paroles LRCLIB, cookies
│   ├── recommendation/   Classifieur de genres + moteur de recommandations
│   └── util/             Parsing JSON, formatage
├── data/
│   ├── local/            Room (entités, DAO, base)
│   ├── prefs/            DataStore (réglages, genres favoris, recherches récentes)
│   ├── LibraryRepository.kt
│   └── MusicRepository.kt
├── playback/
│   ├── PlaybackService.kt       Service média : lecture, pré-résolution, autoplay
│   ├── PlayerController.kt      Pont UI ↔ lecteur, reprise sur erreurs
│   ├── EqualizerController.kt   Égaliseur 5 bandes + basses
│   └── MediaItemMappers.kt
├── di/AppContainer.kt           Injection manuelle, cycle de vie applicatif
└── ui/
    ├── theme/            Design system « nuit » : couleurs, typo, motions
    ├── components/       Composants réutilisables (cartes, lignes, feuilles…)
    ├── navigation/       Routes + transitions
    └── screens/          Accueil, recherche, bibliothèque, détails, lecteur, réglages
```

**Principes :** séparation stricte UI / domaine / données, composants sans logique métier, résolution de flux enveloppée (jamais d'exception brute vers le lecteur), threads respectés (lecteur uniquement sur son thread applicatif, réseau en IO, calculs lourds en `Default`).

---

## Stack technique

| Couche | Technologie |
| --- | --- |
| Langage | Kotlin 2.0 |
| UI | Jetpack Compose + Material 3, navigation Compose |
| Lecture | AndroidX Media3 (ExoPlayer, MediaSessionService) |
| Persistance | Room, DataStore Preferences |
| Réseau | OkHttp (cache disque, jar de cookies), kotlinx.serialization |
| Images | Coil (requêtes dimensionnées à la taille affichée) |
| Extraction audio | Résolution directe multi-clients InnerTube (stratégie yt-dlp), repli NewPipeExtractor |
| Catalogue | API InnerTube de YouTube Music (client WEB_REMIX) |
| Paroles | LRCLIB (synchronisées) + paroles YouTube Music |
| Min / Target SDK | 26 / 35 |

Application **100 % native** : aucune WebView, aucun HTML/CSS/JavaScript.

---

## Tests

```bash
./gradlew :app:testDebugUnitTest
```

La suite (JVM, réseau requis pour les tests du provider) couvre notamment :

- **Moteur de recommandations** : inférence de genre (artistes de référence, mots-clés, seau neutre), pondération favoris/écoutes, sections construites depuis les discographies, **exclusion des vidéos**
- **Priorité audio** : tri ATV → OMV → vidéo, filtrage audio-only de la recherche et de l'accueil
- **Lecteur** : résolution de flux réelle + fetch HTTP 206, résolutions parallèles concurrentes, enveloppe d'erreur propre sur identifiant invalide
- **Paroles** : parsing LRC (offsets, tags multiples) et recherche synchronisée réelle sur LRCLIB
- **Catalogue réel** : recherche, accueil, album et artiste parsés depuis les réponses live (dont les artistes similaires officiels)

---

## Confidentialité

- **Aucun compte, aucun cookie de compte** : les seuls cookies utilisés sont les cookies de visiteur publics de YouTube Music, conservés **en mémoire uniquement** le temps de la session
- **Aucun serveur tiers, aucun traceur, aucune publicité**
- Votre profil d'écoute (artistes, genres, favoris, historique) est calculé et stocké **sur l'appareil uniquement**
- Les requêtes réseau partent vers `music.youtube.com`, `googlevideo.com` (flux) et `lrclib.net` (paroles), comme toute application YouTube Music

---

## Limites connues

Museur repose sur les API **non officielles mais publiques** de YouTube Music — la même technique que des lecteurs libres établis :

- YouTube peut modifier ses endpoints, ses signatures ou **limiter temporairement une adresse IP (erreur 403)** : Museur contourne au mieux (cookies, réessais, résolutions fraîches) et affiche un message clair, mais un blocage IP sévère (VPN/datacenter très utilisé) peut subsister
- Le contenu **premium-exclusif** (haute résolution, certaines niches) peut être inaccessible ou proposer un flux dégradé
- **Pas de mode hors-ligne** ni de synchronisation de compte YouTube pour le moment ; les podcasts sont volontairement exclus (audio uniquement)
- La qualité audio dépend de ce que YouTube sert à l'extraction (souvent Opus ~160 kbps)

Le détail de l'intégration du provider d'origine ([sproft/ytmusic-free-provider](https://github.com/sproft/ytmusic-free-provider), plugin Python pour Music Assistant) et de son équivalent natif dans Museur est documenté dans [`docs/PROVIDER.md`](./docs/PROVIDER.md).

---

## Licences et mentions

- **NewPipeExtractor** — GPLv3 : la distribution de l'APK implique le respect de cette licence, notamment la mise à disposition du code source (ce dépôt)
- **ytmusic-free-provider** — MIT (inspiration du pipeline catalogue + extraction)
- Museur est un projet **indépendant**, non affilié à YouTube, Google, Spotify ou Deezer. L'usage des API non officielles de YouTube est soumis aux conditions d'utilisation de YouTube

---

## Journal des versions

| Version | Nouveautés |
| --- | --- |
| **1.3.5-bêta1** | Le système audio passe en voie directe multi-clients façon yt-dlp en principal (ANDROID_VR et variantes en parallèle, URLs non chiffrées, ~130–400 ms mesurées contre 2,5–3,2 s pour yt-dlp Python sur la même machine) ; l'ancien extracteur ne sert plus que de dernier recours sur les titres bloqués par le bot-check |
| **1.3.5** (officielle) | La beta3 promue stable + passe de stabilisation : threads démons sur le résolveur direct, caches synchronisés, vignette du cache en IO, détection explicite optimisée, comparateur d'historique ignorant le JSON de reprise, réessai paroles sur 403/429, règles R8 de sérialisation renforcées |
| **1.3.4-bêta3** | Clone de la maquette de référence au pixel près : fond noir pur, chips jaune/blanc, hero plat pochette inset + bouton lecture en coin, grille « Reprendre » 2 colonnes, mini-lecteur flottant sans progression, navigation basse icônes seules |
| **1.3.4-bêta2** | Refonte « studio » : surfaces plates, barres attachées pleines largeur (mini-lecteur + navigation), hero plat à panneau latéral, sauts rapides compacts, lecteur épuré, détails sans bannière floue, tuiles genre plates ; glisser-vers-bas pour fermer le lecteur ; reprise de lecture (file + position) ; égaliseur à faders verticaux animés ; accent dynamique, explicites, tri A→Z, écran allumé ; playlist temps réel scorée qui prolonge la file en continu ; badge explicite, compteurs d'écoutes, durées totales |
| **1.3.4-bêta1** | Résolution audio directe façon yt-dlp (clients InnerTube parallèles ANDROID_VR/Android/TV, URLs non chiffrées, repli NewPipeExtractor) pour un démarrage < 1 s visé ; refonte d'interface majeure (hero asymétrique, sauts rapides en grille, grandes cartes éditoriales, lecteur élargi) |
| **1.3.4** (officielle) | Refonte design complète « nuit » ; lecteur glisser-vers-bas, écran allumé, entrée égaliseur ; **vrai égaliseur vertical animé** (faders par bande de fréquence) ; réglages étendus (accent dynamique, explicites, tri A→Z, qualité audio réellement câblée) ; **playlist temps réel scorée** (artiste + genre + similarité + durée) qui prolonge la file avant la fin ; canevas personnalisés pour les mixes, genres et humeurs ; mix automatique élargi à 30 titres |
| **1.3.3-beta3** | Vitesse de lecture quasi instantanée (verrou par titre, pré-résolution parallèle, cookies préchauffés) ; lag de la bibliothèque supprimé (statistiques hors thread principal, classifieur mémoïsé) |
| **1.3.3-beta2** | Correctif du crash à la lecture (confinement de thread ExoPlayer) ; erreurs d'extraction enveloppées ; règles R8 durcies |
| **1.3.3-beta** | Refonte design complète « nuit » ; hero Ton Flow immersif ; **audio uniquement** (zéro vidéo/podcast) |
| **1.3.2-bêta** | Recommandations façon YTM (discographies, nouveautés, similaires) ; design unslop intermédiaire |
| **1.3.2** | Recommandations par artiste/genre (fin des similarités de titres) ; pré-résolution des titres suivants |
| **1.3.1** | Correctif 403 : cookies de visiteur obligatoires, réessai automatique, sonde de flux avec nouvelles tentatives |
| **1.3.0** | Priorité aux titres audio (ATV) ; hero repensé ; playlist automatique « Mix automatique » + continuation automatique ; paroles synchronisées réparées |
| **1.2.0** | Textes lisibles partout (fix noir sur noir) ; moteur de recommandations v1 ; animations et performances |
| **1.0.0** | Première version : catalogue InnerTube, lecture Media3 background, bibliothèque Room, égaliseur, paroles LRCLIB |

---

<div align="center">

**MUSEUR.**

*La musique, autrement.*

[Télécharger l'APK](https://github.com/arthurbldis2-bot/Museur-La-musique-autrement./releases/tag/1.3.5-beta1) · [Compiler depuis les sources](#compiler-depuis-les-sources) · [Documentation du provider](./docs/PROVIDER.md)

</div>
