# Exercice CI/CD SwapCampus — Geoffroy Kevan / Omar Tir

Exercice du skill **Mobile CI/CD** (II.3510). SwapCampus marche, mais son pipeline n'est pas fini : à vous de faire en sorte que GitHub teste et compile l'app tout seul à chaque push, puis de voir un test casser le pipeline.

Durée : **environ 20 minutes**. Rien à installer, tout se fait sur GitHub dans le navigateur.
Slides de la présentation : `docs/Mobile_CICD_Presentation.pptx`

## Les étapes

| Partie | À faire | Temps |
|--------|---------|-------|
| 0 | Forker le dépôt et activer Actions | 2 min |
| 1 | Compléter les 4 TODO de `.github/workflows/android-ci.yml` | 10 min |
| 2 | Rouge puis vert : activer un test qui échoue, puis corriger le code | 8 min |
| Bonus | Recevoir l'app sur son téléphone avec Fastlane + Firebase | à la maison |

## Partie 0 — Fork

1. Bouton **Fork** en haut à droite.
2. Dans votre fork, onglet **Actions** → activer les workflows.

Pour modifier un fichier : l'ouvrir sur GitHub, cliquer sur le crayon ✏️, puis **Commit changes**.

## Partie 1 — La CI

Dans `.github/workflows/android-ci.yml`, il manque 4 choses :

| TODO | À écrire |
|------|----------|
| 1 | lancer le workflow à chaque push sur `main` |
| 2 | installer Java 25 avec `actions/setup-java@v5` |
| 3 | lancer les tests : `./gradlew :shared:testDebugUnitTest` |
| 4 | construire l'APK : `./gradlew :androidApp:assembleDebug` |

Commit, puis onglet **Actions**. C'est bon quand le run est **vert** et qu'on peut télécharger `swapcampus-debug` en bas de la page. Le premier run prend quelques minutes, les suivants vont plus vite.

<details><summary>Solution (essayez d'abord !)</summary>

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```
```yaml
      - name: Set up JDK 25
        uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 25
```
```yaml
      - name: Run unit tests
        run: ./gradlew :shared:testDebugUnitTest

      - name: Build debug APK
        run: ./gradlew :androidApp:assembleDebug
```
</details>

## Partie 2 — Rouge puis vert

Nouvelle règle : **une annonce ne peut pas dépasser 5000 €**. Le test existe déjà mais il est désactivé.

1. Dans `shared/src/commonTest/.../data/ListingPriceLimitTest.kt`, supprimer la ligne `@Ignore(...)`. Commit.
2. Le run passe au **rouge**. Cliquez dessus pour voir quel test échoue : la CI a attrapé le bug avant que quelqu'un installe l'app.
3. Dans `shared/src/commonMain/.../data/ListingRepository.kt`, ajouter la règle dans `checkRules()`. Commit.
4. Le run repasse au **vert**.

<details><summary>Solution</summary>

```kotlin
if (price > 5000.0) {
    throw IllegalArgumentException("The price cannot exceed 5000 €")
}
```
</details>

## Bonus — l'app sur votre téléphone

Compléter `fastlane/Fastfile` (TODO 2.x) et `.github/workflows/android-cd-firebase.yml` (TODO 3.x), puis :

1. **Firebase** : nouveau projet, app Android `com.example.swapcampus_geoffroykevan`, copier l'ID d'application.
2. **App Distribution** : groupe `classmates` avec votre e-mail.
3. **Google Cloud** : compte de service *Firebase App Distribution Admin*, clé JSON.
4. **GitHub** : secrets `FIREBASE_APP_ID` et `FIREBASE_SERVICE_ACCOUNT_JSON`.
5. **Actions → CD - Firebase App Distribution → Run workflow**. Vous recevez un mail, et vous installez l'app avec Firebase App Tester (Android 16 minimum).

Solution complète : https://github.com/Cursorr/SwapCampus_GeoffroyKevan
