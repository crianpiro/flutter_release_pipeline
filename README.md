# flutter_release_pipeline

A reusable GitHub Actions workflow that builds a Flutter app for iOS, Android,
macOS and Windows, tags and publishes a GitHub release, and ships to testers
through App Store Connect, Firebase App Distribution and Google Play — all
driven by keywords in the commit message.

An app repository keeps a ~30-line caller workflow and nothing else. The
release logic, the guards and the platform quirks live here, once.

## Usage

Add `.github/workflows/release.yaml` to the app repository:

```yaml
name: "Build & distribute"

on:
  push:
    branches: [main]

# Never let two releases race for the same version, and never cancel one midway.
concurrency:
  group: build-version
  cancel-in-progress: false

jobs:
  pipeline:
    uses: crianpiro/flutter_release_pipeline/.github/workflows/release.yaml@v3
    # The release job pushes the version bump and the tag.
    permissions:
      contents: write
    with:
      artifact-name: myapp
    secrets:
      P12_BASE64: ${{ secrets.P12_BASE64 }}
      P12_PASSWORD: ${{ secrets.P12_PASSWORD }}
      PROVISIONING_PROFILE_BASE64: ${{ secrets.PROVISIONING_PROFILE_BASE64 }}
      EXPORT_OPTIONS: ${{ secrets.EXPORT_OPTIONS }}
      RUNNER_KEYCHAIN_PASSWORD: ${{ secrets.RUNNER_KEYCHAIN_PASSWORD }}
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
      KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
      FIREBASE_ANDROID_APP_ID: ${{ secrets.FIREBASE_ANDROID_APP_ID }}
      FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT: ${{ secrets.FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT }}
      PLAY_SERVICE_ACCOUNT: ${{ secrets.PLAY_SERVICE_ACCOUNT }}
      APPLE_API_KEY_ID: ${{ secrets.APPLE_API_KEY_ID }}
      APPLE_API_KEY_ISSUER_ID: ${{ secrets.APPLE_API_KEY_ISSUER_ID }}
      APPLE_API_KEY_BASE64: ${{ secrets.APPLE_API_KEY_BASE64 }}
```

Secrets are passed one by one rather than with `secrets: inherit`, because
`inherit` only works between repositories of the same organisation or
enterprise, and this repository is not in the app's organisation.

The caller has to declare `permissions` and `concurrency` itself: a called
workflow can only narrow the permissions it is given, and the concurrency
guard is a property of the app repository.

## Commit-message keywords

Any push whose head commit carries neither `build-version` nor
`build-desktop-version` does nothing.

```
build-version                                                    build, tag, release
build-version 1.4.0                                              ...at a version you name
build-version distribute-testflight                              ...and ship the IPA to App Store Connect (TestFlight)
build-version distribute-firebase-apk                            ...and ship the APK to Firebase App Distribution
build-version distribute-play                                    ...and ship an App Bundle to Google Play
build-version distribute-testflight distribute-firebase-apk      ...any combination of them
groups: qa, management                                           Firebase tester groups for this release
track: beta                                                      Google Play track for this release
flavor: prod                                                     the flavor to release (flavored apps only)

build-version build-desktop-version                  ...also attach macOS and Windows builds
build-version build-desktop-version desktop-macos    ...macOS only
build-version build-desktop-version desktop-windows  ...Windows only

build-desktop-version                                desktop release: build macOS and Windows, tag, release
build-desktop-version 1.4.0                          ...at a version you name
build-desktop-version desktop-macos                  ...macOS only
build-desktop-version desktop-windows                ...Windows only
```

`distribute-ios` and `distribute-android`, the names before v3, fail the run
early with a message naming the keyword to use (see
[Changes in v3](#changes-in-v3)).

Either `build-version` or `build-desktop-version` bumps the version, tags and
publishes a GitHub release. Mobile is built only on `build-version`, so a
desktop release carries only its desktop artifacts; the iOS and Android files
stay on the release that built them.

Put the keywords in the **pull request title**, so a squash merge carries them
onto the branch; the pull request description becomes the release notes.

**HTML comments are ignored.** `<!-- … -->` is removed from the message before
keywords are read and before the release notes are built. A pull request
template can therefore keep its guidance, including example keywords, in
comments: they neither start a release nor reach testers. They
reach the GitHub release, Firebase testers, the TestFlight build's
"What's New" and the Google Play release's "What's new" (shortened to Play's
500 characters). The subject line is used when there is no body.

### Versioning

`pubspec.yaml` holds the version (`X.Y.Z+N`) and stays the single source of
truth. A version named after `build-version` (or `build-desktop-version`) is
written there; with none, the patch is bumped. The build number increments
either way, because App Store Connect permanently refuses a build number it
has seen. The bump is committed
back to the branch and tagged `<tag-prefix>X.Y.Z` (`vX.Y.Z` by default) only
after every artifact has built, so a failed build leaves nothing behind.

A failed distribution is different. When one store rejects the build but
another accepted it, testers already have that version, so it is tagged and
released all the same; the run still fails, and the release job's summary
names the store that did not get the build. Only when no distribution landed
does the failure hold the release back.

A run fails early, before building anything, when:

- the version is already in `pubspec.yaml` or already tagged;
- a keyword names a version other than the one being built
  (`build-version 1.0.7 distribute-testflight 1.0.5`, or
  `build-version 1.0.7 build-desktop-version 1.0.8`);
- distribution is asked for a platform the app has opted out of, or without
  `build-version` (a desktop release builds no mobile artifact to ship);
- a release would contain no artifact at all;
- the `groups:` line is not a comma-separated list of aliases;
- the `track:` line is not a single track name, with `distribute-play`.

`build-desktop-version` alone is a release like any other: it bumps, tags and
releases under the same rules, with only the desktop builds it made attached.
(Before v2 it built what `pubspec.yaml` already said and released nothing; see
[Changes in v2](#changes-in-v2).)

### Platforms

| Platform | On `build-version` | On `build-desktop-version` alone |
|---|---|---|
| iOS | built unless `ios: false` | not built |
| Android | built unless `android: false` | not built |
| macOS | built only with `build-desktop-version` too | built unless only Windows is named |
| Windows | built only with `build-desktop-version` too | built unless only macOS is named |

Mobile is opt-out per app, not per commit: a release always carries every
mobile platform the app has. Desktop is opt-in per commit. Distribution is
always opt-in.

### Google Play

`distribute-play` builds an Android App Bundle (`.aab`) next to the APK — Play
accepts only bundles for new apps — and uploads it with
[`crianpiro/distribute_to_play_console`](https://github.com/crianpiro/distribute_to_play_console).
`distribute-firebase-apk` is Firebase App Distribution; a commit can name both.

- **Track.** A `track: <name>` line picks the track for this release:
  `internal`, `alpha` (closed testing), `beta` (open testing), `production`,
  or a custom closed testing track. Without it, `default-play-track` applies.
- **Status.** `play-release-status` is `completed` (rolled out to the track)
  or `draft`. Use `draft` until the app's first release has been rolled out
  from the Play Console: until then Play accepts nothing else.
- **Version code.** It is the build number, which every release bumps, so
  Play never sees one twice.
- **Package name.** Read from the bundle, so a flavored app needs no
  per-flavor package setting.
- **Crash reports.** When the app is shrunk with R8 (Flutter's default for
  release builds), the mapping file is uploaded with the bundle.
- **The GitHub release** carries the `.aab` as well as the `.apk`, when one
  was built.

## Inputs

| Input | Default | |
|---|---|---|
| `working-directory` | `.` | Directory of the app's `pubspec.yaml`, relative to the repository root. See [Several apps in one repository](#several-apps-in-one-repository). |
| `tag-prefix` | `v` | Prepended to the version to name the tag and the release: `v1.4.0`. May be empty. A flavored release leads with the flavor (`prod-v1.4.0`) unless the prefix places it with `{flavor}`. |
| `flavor` | empty | The flavor to build and release. See [Flavors](#flavors). |
| `target` | `lib/main.dart`, or `lib/main_{flavor}.dart` with a flavor | Dart entry point, relative to `working-directory`. `{flavor}` is replaced by the flavor. Checked before any build starts. |
| `ios` | `true` | Build the IPA on a release. `false` for an app with no iOS target. |
| `android` | `true` | Build the APK on a release. `false` for an app with no Android target. |
| `linux-runner` | `ubuntu-latest` | `runs-on` for the Linux jobs (resolve, Android, Firebase, Google Play, release). |
| `macos-runner` | `macos-latest` | `runs-on` for the iOS, macOS and App Store Connect jobs. |
| `windows-runner` | `windows-latest` | `runs-on` for the Windows job. |
| `artifact-name` | repository name | Prefix of every artifact file: `<name>-1.4.0+12.ipa`, `<name>-macos-1.4.0+12.zip`. |
| `java-version` | `17` | JDK for the Android build. |
| `env-file` | empty | A file the app bundles but doesn't commit, such as `.env`, relative to `working-directory`. Each build job writes the `ENV_FILE` secret into it before building, and deletes it when the job ends. |
| `enforce-lockfile` | `true` | Install with `flutter pub get --enforce-lockfile`. Set `false` if the app does not commit `pubspec.lock`. The iOS job passes it on to `crianpiro/build_flutter_app`, which installs its dependencies itself and honours it from v2.2.0. |
| `refresh-cocoapods` | `true` | Run `pod repo update` before the macOS build. A stale index reports "could not find compatible versions for pod X", which reads like a dependency conflict. |
| `uses-non-exempt-encryption` | `false` | The export-compliance answer posted to App Store Connect. |
| `default-firebase-groups` | `default` | Firebase group aliases used when the commit has no `groups:` line. |
| `default-play-track` | `internal` | Google Play track used when the commit has no `track:` line. |
| `play-release-status` | `completed` | `completed` or `draft`. Use `draft` for an app whose first release has not been rolled out from the Play Console yet. |

The runner inputs take either a plain label or a JSON object or array, for
self-hosted runners:

```yaml
with:
  linux-runner: '{"group": "my-runners", "labels": ["self-hosted", "Linux", "X64"]}'
  macos-runner: '["self-hosted", "macOS", "ARM64"]'
```

The workflow also exposes `version`, `build_number`, `tag`, `flavor` and
`release_requested` as outputs, for a caller that chains further jobs after it.

### Several apps in one repository

Point each app's caller at its directory and give it its own tag prefix, so
the apps' versions never claim each other's tags:

```yaml
# .github/workflows/release-mobile.yaml
on:
  push:
    branches: [main]
    paths: ["apps/mobile/**"]

concurrency:
  group: build-version
  cancel-in-progress: false

jobs:
  pipeline:
    uses: crianpiro/flutter_release_pipeline/.github/workflows/release.yaml@v3
    permissions:
      contents: write
    with:
      working-directory: apps/mobile
      tag-prefix: mobile-v
      artifact-name: mobile
    secrets: ...
```

- **`paths:`** decides which apps a keyword commit releases: only those whose
  directory it touches. Without it, one `build-version` commit releases every
  app in the repository.
- **One concurrency group for all of them.** The callers then run one after
  another rather than racing to push their version bumps.
- **The second app's bump goes on top of the first.** When the branch has
  moved since the build started, the release job checks what moved it. Other
  apps' `Release … [skip ci]` bumps are fine, and its own bump is replayed on
  top of them. Any other commit is code this run did not build, so the release
  fails rather than tag past it.

## Flavors

Each release of a flavored app is a release of **one** flavor, named in the
commit message, and distribution goes only to that flavor's testers:

```
build-version distribute-testflight distribute-firebase-apk
flavor: prod
```

A commit that names a flavor the app doesn't have fails before anything
builds, and so does one that names none, unless the caller sets a
`default-flavor` on `resolve-flavor`. Leave that unset when no flavor is the
obvious one: a release built from the wrong flavor still consumes the version.

### What a flavored release produces

| | Without a flavor | With `flavor: prod` |
|---|---|---|
| Entry point | `lib/main.dart` | `lib/main_prod.dart` (override with `target`) |
| Tag and release | `v1.4.0` | `prod-v1.4.0` |
| Artifacts | `myapp-1.4.0+12.apk` | `myapp-prod-1.4.0+12.apk` |

All flavors share one version line, because they share one `pubspec.yaml`:
releasing `prod` at 1.4.0 and then `dev` gives `dev-v1.4.1`. Every version
belongs to exactly one flavor's release.

### Per-flavor secrets

Each flavor reads its secrets with its name upper-cased as a suffix:
`PROVISIONING_PROFILE_BASE64_PROD`, `FIREBASE_ANDROID_APP_ID_DEV`. A secret
without the suffix is the shared fallback, for what flavors usually have in
common: one distribution certificate, one upload keystore, one App Store
Connect API key. Typically per flavor are `PROVISIONING_PROFILE_BASE64`,
`EXPORT_OPTIONS` and `FIREBASE_ANDROID_APP_ID` (each flavor has its own bundle
id), and `FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT` when flavors live in separate
Firebase projects.

A reusable workflow can only receive secrets under names it declares, so the
caller picks each flavor's secrets itself. That is why a flavored caller has
one job more: the `resolve-flavor` action reads the flavor from the commit
first, and the secrets are looked up with its suffix.

```yaml
name: "Build & distribute"

on:
  push:
    branches: [main]

concurrency:
  group: build-version
  cancel-in-progress: false

jobs:
  flavor:
    # Only release commits need a flavor; every other push skips both jobs.
    if: >-
      contains(github.event.head_commit.message, 'build-version') ||
      contains(github.event.head_commit.message, 'build-desktop-version')
    runs-on: ubuntu-latest
    outputs:
      flavor: ${{ steps.flavor.outputs.flavor }}
      suffix: ${{ steps.flavor.outputs.suffix }}
    steps:
      - id: flavor
        uses: crianpiro/flutter_release_pipeline/.github/actions/resolve-flavor@v3
        with:
          flavors: dev, prod
          # default-flavor: prod   # for commits that name no flavor

  pipeline:
    needs: flavor
    uses: crianpiro/flutter_release_pipeline/.github/workflows/release.yaml@v3
    permissions:
      contents: write
    with:
      flavor: ${{ needs.flavor.outputs.flavor }}
      artifact-name: myapp
    # Each line takes the flavor's own secret, and falls back to the shared one.
    secrets:
      P12_BASE64: ${{ secrets[format('P12_BASE64_{0}', needs.flavor.outputs.suffix)] || secrets.P12_BASE64 }}
      P12_PASSWORD: ${{ secrets[format('P12_PASSWORD_{0}', needs.flavor.outputs.suffix)] || secrets.P12_PASSWORD }}
      PROVISIONING_PROFILE_BASE64: ${{ secrets[format('PROVISIONING_PROFILE_BASE64_{0}', needs.flavor.outputs.suffix)] || secrets.PROVISIONING_PROFILE_BASE64 }}
      EXPORT_OPTIONS: ${{ secrets[format('EXPORT_OPTIONS_{0}', needs.flavor.outputs.suffix)] || secrets.EXPORT_OPTIONS }}
      # Only with the env-file input:
      # ENV_FILE: ${{ secrets[format('ENV_FILE_{0}', needs.flavor.outputs.suffix)] || secrets.ENV_FILE }}
      RUNNER_KEYCHAIN_PASSWORD: ${{ secrets.RUNNER_KEYCHAIN_PASSWORD }}
      KEYSTORE_BASE64: ${{ secrets[format('KEYSTORE_BASE64_{0}', needs.flavor.outputs.suffix)] || secrets.KEYSTORE_BASE64 }}
      KEYSTORE_PASSWORD: ${{ secrets[format('KEYSTORE_PASSWORD_{0}', needs.flavor.outputs.suffix)] || secrets.KEYSTORE_PASSWORD }}
      KEY_PASSWORD: ${{ secrets[format('KEY_PASSWORD_{0}', needs.flavor.outputs.suffix)] || secrets.KEY_PASSWORD }}
      KEY_ALIAS: ${{ secrets[format('KEY_ALIAS_{0}', needs.flavor.outputs.suffix)] || secrets.KEY_ALIAS }}
      FIREBASE_ANDROID_APP_ID: ${{ secrets[format('FIREBASE_ANDROID_APP_ID_{0}', needs.flavor.outputs.suffix)] || secrets.FIREBASE_ANDROID_APP_ID }}
      FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT: ${{ secrets[format('FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT_{0}', needs.flavor.outputs.suffix)] || secrets.FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT }}
      PLAY_SERVICE_ACCOUNT: ${{ secrets[format('PLAY_SERVICE_ACCOUNT_{0}', needs.flavor.outputs.suffix)] || secrets.PLAY_SERVICE_ACCOUNT }}
      APPLE_API_KEY_ID: ${{ secrets[format('APPLE_API_KEY_ID_{0}', needs.flavor.outputs.suffix)] || secrets.APPLE_API_KEY_ID }}
      APPLE_API_KEY_ISSUER_ID: ${{ secrets[format('APPLE_API_KEY_ISSUER_ID_{0}', needs.flavor.outputs.suffix)] || secrets.APPLE_API_KEY_ISSUER_ID }}
      APPLE_API_KEY_BASE64: ${{ secrets[format('APPLE_API_KEY_BASE64_{0}', needs.flavor.outputs.suffix)] || secrets.APPLE_API_KEY_BASE64 }}
```

The `flavor` job only reads the commit message, so it runs anywhere; point
`runs-on` at a self-hosted runner if hosted minutes matter.

Prefer the fallback for anything genuinely shared rather than duplicating it
under every suffix: a certificate renewed in one place cannot be forgotten in
another.

### Setting the flavors up in the app

The pipeline builds with `--flavor <name>`, so every platform it builds has to
know the flavor by exactly that name.

- **Android** — a `productFlavors` entry per flavor in
  `android/app/build.gradle(.kts)`, usually with its own `applicationIdSuffix`
  ([Set up Flutter flavors for Android](https://docs.flutter.dev/deployment/flavors)).
  The release signing config read from the environment (see
  [What the app has to provide](#what-the-app-has-to-provide)) applies to
  every flavor.
- **iOS** — in `ios/Runner.xcworkspace`, an Xcode **scheme named exactly like
  the flavor**, with build configurations `Debug-<flavor>`,
  `Profile-<flavor>` and `Release-<flavor>`, and the flavor's bundle id set on
  them ([Set up Flutter flavors for iOS and macOS](https://docs.flutter.dev/deployment/flavors-ios)).
  Each bundle id then needs its own App ID, App Store provisioning profile and
  App Store Connect app record (see [iOS signing](#ios-signing)), and its own
  `EXPORT_OPTIONS_<FLAVOR>` mapping that bundle id to that profile. An
  existing `ios/Podfile` has to list the new configurations next to the
  original ones (the guide's *Update Podfiles* step):

  ```ruby
  project 'Runner', {
    'Debug' => :debug, 'Debug-dev' => :debug, 'Debug-prod' => :debug,
    'Profile' => :release, 'Profile-dev' => :release, 'Profile-prod' => :release,
    'Release' => :release, 'Release-dev' => :release, 'Release-prod' => :release,
  }
  ```

- **macOS** — the same schemes and configurations, made again in
  `macos/Runner.xcworkspace` (the same
  [iOS and macOS guide](https://docs.flutter.dev/deployment/flavors-ios)), and
  the same `project` mapping in `macos/Podfile`. The build lands in
  `build/macos/Build/Products/Release-<flavor>/`, which the pipeline expects.
- **Windows** — Flutter's `--flavor` covers Android, iOS and macOS only. A
  flavored Windows build compiles the flavor's entry point and nothing more,
  so anything the flavor changes must come from that entry point; `appFlavor`
  reads `null` there. From Flutter 3.47 a `default-flavor` in the pubspec puts
  the build in `build/windows/<arch>/<flavor>/runner/Release/` instead of
  `build/windows/<arch>/runner/Release/`; the pipeline accepts either.
- **Firebase** — each flavor's Android application id is a separate app in
  Firebase, so each has its own `FIREBASE_ANDROID_APP_ID_<FLAVOR>`. If the
  flavors live in different Firebase projects, the service account and the
  tester groups are per project too.
- **Google Play** — each flavor's application id is a separate app in the Play
  Console. The package name is read from the bundle, so one
  `PLAY_SERVICE_ACCOUNT` invited to every flavor's app is enough; a
  `PLAY_SERVICE_ACCOUNT_<FLAVOR>` is only needed when they sit in different
  developer accounts.

## Secrets

All are optional at the interface, so an app that opts out of a platform
passes nothing for it. The job that needs a secret fails, naming it, when it is
missing.

| Secret | Needed for |
|---|---|
| `GIT_TOKEN` | `flutter pub get` fetching private Git dependencies on github.com (read access is enough). |
| `ENV_FILE` | The contents of the `env-file` file, written byte for byte. Required when `env-file` is set. |
| `P12_BASE64`, `P12_PASSWORD` | iOS distribution certificate. |
| `PROVISIONING_PROFILE_BASE64` | iOS provisioning profile. |
| `EXPORT_OPTIONS` | Contents of `ios/ExportOptions.plist`. |
| `RUNNER_KEYCHAIN_PASSWORD` | Password for the temporary keychain the iOS build creates. |
| `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`, `KEY_ALIAS` | Android release signing. |
| `FIREBASE_ANDROID_APP_ID`, `FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT` | `distribute-firebase-apk`. |
| `PLAY_SERVICE_ACCOUNT` | `distribute-play` (Google Play service account JSON key). |
| `APPLE_API_KEY_ID`, `APPLE_API_KEY_ISSUER_ID`, `APPLE_API_KEY_BASE64` | `distribute-testflight` (App Store Connect API key). |

`GIT_TOKEN` reaches git through a credential helper that reads it at call time,
so the token never appears in a remote URL, the process table, or the runner's
global `.gitconfig`. The release job pushes with the automatic `GITHUB_TOKEN`,
not this one.

## Getting the secrets

Everything below ends as a repository secret of the **app** repository
(Settings → Secrets and variables → Actions; see
[GitHub's guide](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)).
Piping a value straight into `gh secret set` is safer than copying it through
the clipboard, which can add or drop a trailing newline:

```bash
base64 -i certificate.p12 | gh secret set P12_BASE64
gh secret set EXPORT_OPTIONS < ios/ExportOptions.plist
gh secret set P12_PASSWORD          # prompts for the value
```

The `base64 -i` spelling is macOS's; on Linux use `base64 -w0 <file>`.

### iOS signing

You need a paid Apple Developer Program membership, the app's bundle id
registered under Identifiers, and its record created in App Store Connect
([Add a new app](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app))
before the first upload. GitHub's
[Installing an Apple certificate on macOS runners](https://docs.github.com/en/actions/use-cases-and-examples/deploying/installing-an-apple-certificate-on-macos-runners-for-xcode-development)
walks through the first three secrets end to end.

- **`P12_BASE64`, `P12_PASSWORD`** — an **Apple Distribution** certificate
  with its private key, exported as `.p12`.
  1. [Create a certificate signing request](https://developer.apple.com/help/account/certificates/create-a-certificate-signing-request)
     in Keychain Access.
  2. In [Certificates](https://developer.apple.com/account/resources/certificates/list),
     create an *Apple Distribution* certificate from it
     ([overview](https://developer.apple.com/help/account/certificates/certificates-overview)),
     download it and double-click it into your keychain.
  3. In Keychain Access → My Certificates, select the certificate together
     with its private key and
     [export it](https://support.apple.com/guide/keychain-access/import-and-export-keychain-items-kyca35961/mac)
     as `.p12`. The password you choose there is `P12_PASSWORD`; base64 of the
     file is `P12_BASE64`.
- **`PROVISIONING_PROFILE_BASE64`** — an
  [App Store provisioning profile](https://developer.apple.com/help/account/provisioning-profiles/create-an-app-store-provisioning-profile)
  for the bundle id, tied to that certificate. Base64 of the downloaded
  `.mobileprovision`. It expires yearly, and must be regenerated whenever the
  certificate changes.
- **`EXPORT_OPTIONS`** — the plain XML contents of an `ExportOptions.plist`
  that maps the bundle id to the profile above. The easiest way to get one is
  to archive once in Xcode (Product → Archive → Distribute App → App Store
  Connect → Export); the export folder contains it. Otherwise write it by hand:

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
  <dict>
    <key>method</key>
    <string>app-store-connect</string>
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>signingStyle</key>
    <string>manual</string>
    <key>provisioningProfiles</key>
    <dict>
      <key>com.example.app</key>
      <string>Name of the App Store profile</string>
    </dict>
  </dict>
  </plist>
  ```

  `app-store-connect` needs Xcode 15.3 or later; older Xcode spells it
  `app-store`. The team id is under Membership details in your
  [developer account](https://developer.apple.com/account).
- **`RUNNER_KEYCHAIN_PASSWORD`** — not issued by anyone: any random string.
  It locks the temporary keychain the build creates.

  ```bash
  openssl rand -base64 32 | gh secret set RUNNER_KEYCHAIN_PASSWORD
  ```

### App Store Connect (`distribute-testflight`)

- **`APPLE_API_KEY_ID`, `APPLE_API_KEY_ISSUER_ID`, `APPLE_API_KEY_BASE64`** —
  a team API key
  ([Creating API keys](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api)).
  1. In [App Store Connect → Users and Access → Integrations → App Store Connect API](https://appstoreconnect.apple.com/access/integrations/api),
     generate a **Team Key** with the **App Manager** role. Only the Account
     Holder can request API access the first time.
  2. The page shows the **Issuer ID** above the keys table and the **Key ID**
     in the key's row.
  3. Download the `AuthKey_<KEYID>.p8`. Apple offers it **once**; keep it
     somewhere safe.

  ```bash
  base64 -i AuthKey_XXXXXXXXXX.p8 | gh secret set APPLE_API_KEY_BASE64
  ```

### Android signing

- **`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`, `KEY_ALIAS`** — an
  upload keystore
  ([Flutter](https://docs.flutter.dev/deployment/android#create-an-upload-keystore),
  [Android](https://developer.android.com/studio/publish/app-signing#generate-key)):

  ```bash
  keytool -genkey -v -keystore upload-keystore.jks -storetype JKS \
    -keyalg RSA -keysize 2048 -validity 10000 -alias upload
  ```

  The store password and key password `keytool` asks for are
  `KEYSTORE_PASSWORD` and `KEY_PASSWORD`; the `-alias` is `KEY_ALIAS`; base64
  of the `.jks` is `KEYSTORE_BASE64`. Back the keystore up: an app already
  installed by testers only accepts updates signed with the same key.

### Firebase App Distribution (`distribute-firebase-apk`)

The Android app has to be registered in a Firebase project, and App
Distribution opened once in the console for it.

- **`FIREBASE_ANDROID_APP_ID`** — in the
  [Firebase console](https://console.firebase.google.com/), Project settings →
  General → Your apps → the Android app's **App ID**, of the form
  `1:1234567890:android:0a1b2c3d4e5f67890`
  ([reference](https://firebase.google.com/docs/app-distribution/android/distribute-cli)).
- **`FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT`** — the whole JSON key of a
  service account allowed to upload
  ([Authenticate with a service account](https://firebase.google.com/docs/app-distribution/authenticate-service-account)).
  1. In the Google Cloud console for the same project, IAM & Admin → Service
     accounts → create one, and grant it **Firebase App Distribution Admin**.
  2. On that account, Keys → Add key → JSON
     ([Create and delete keys](https://cloud.google.com/iam/docs/keys-create-delete)).
  3. `gh secret set FIREBASE_DISTRIBUTION_SERVICE_ACCOUNT < key.json`, then
     delete the local file.
- **Tester groups** are not a secret, but a build sent to a group alias that
  does not exist fails. Create the groups under App Distribution → Testers &
  Groups ([Manage testers](https://firebase.google.com/docs/app-distribution/manage-testers)):
  either one aliased `default`, or set `default-firebase-groups` to an alias
  you have.

### Google Play (`distribute-play`)

The app has to exist in the
[Play Console](https://play.google.com/console), and its very first build has
to be uploaded there by hand; the API cannot create an app.

- **`PLAY_SERVICE_ACCOUNT`** — the whole JSON key of a Google Cloud service
  account invited to the Play developer account.
  1. In the [Google Cloud console](https://console.cloud.google.com/iam-admin/serviceaccounts),
     in any project, create a service account. It needs no Cloud IAM role.
  2. Enable the
     [Google Play Android Developer API](https://console.cloud.google.com/apis/library/androidpublisher.googleapis.com)
     in that project.
  3. On the account, Keys → Add key → JSON.
  4. In the Play Console, Users and permissions → Invite new users: the
     service account's email, with *Release to testing tracks* on the app (and
     *Release to production…* to publish there). A new invitation can take a
     while to start working.
  5. `gh secret set PLAY_SERVICE_ACCOUNT < key.json`, then delete the local
     file.

  [`distribute_to_play_console`](https://github.com/crianpiro/distribute_to_play_console#getting-the-credentials)
  has the details.

### Private Git dependencies

- **`GIT_TOKEN`** — only when `pubspec.yaml` pulls packages from private
  GitHub repositories. A
  [fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
  whose resource owner is the account or organisation that owns those
  repositories, limited to them, with **Contents: read-only**. An organisation
  may have to approve the token before it works.

## What the app has to provide

- **`pubspec.yaml`** with `version: X.Y.Z+N` and the Flutter version under
  `environment: flutter:`, which is where `subosito/flutter-action` reads it.
- **Android signing read from the environment.** The keystore path and
  passwords reach Gradle as environment variables, not through
  `key.properties`, because a shell and `java.util.Properties` both silently
  alter passwords containing `$`, backticks, backslashes or non-ASCII
  characters. In `android/app/build.gradle.kts`:

  ```kotlin
  signingConfigs {
      create("release") {
          storeFile = System.getenv("ANDROID_KEYSTORE_FILE")?.let { file(it) }
          storePassword = System.getenv("ANDROID_KEYSTORE_PASSWORD")
          keyAlias = System.getenv("ANDROID_KEY_ALIAS")
          keyPassword = System.getenv("ANDROID_KEY_PASSWORD")
      }
  }
  ```

- **The entry point** inside `working-directory`: `lib/main.dart`, or
  `lib/main_<flavor>.dart` for a flavored app, unless `target` says otherwise.

Desktop artifacts are not signed: the macOS `.app` is ad-hoc signed and
Gatekeeper refuses it until it is signed with a Developer ID and notarised;
the Windows `.exe` raises a SmartScreen warning.

## Releasing this repository

Each release gets two tags:

- a fixed version tag, `vMAJOR.MINOR.PATCH`, which never moves once it is
  pushed and has a GitHub release with notes;
- the major tag, `v3`, which moves to the newest fixed version of that major
  (`v1` and `v2` stay on the last release of theirs).

Callers pin the major tag (`@v3`) and pick up every compatible release. A
caller that needs to stay on a known release (for example, to step back after
a release broke it) pins a fixed version instead (`@v3.0.0`).

The workflow also references its own `ensure-yq` action by the major tag,
because a called workflow's `./` is the caller's checkout, not this
repository. A caller pinned to `@v3.0.0` therefore still gets the `ensure-yq`
that `v3` points at today. Pinning a fixed version gives you that version's
workflow, but not that version's `ensure-yq`.

To release, from the merged commit on `main`:

1. Choose the next version. Bump the patch for a fix, and the minor for
   anything new that existing callers do not have to adopt.
2. Tag it and push the tag:
   `git tag -a v3.1.0 -m "v3.1.0" && git push origin v3.1.0`.
3. Publish the release, listing what changed for callers:
   `gh release create v3.1.0 --verify-tag --title v3.1.0 --notes-file notes.md`.
4. Move the major tag:
   `git tag -fa v3 -m "v3: reusable Flutter build & release workflow" v3.1.0^{} && git push --force origin v3`.

A breaking change (a renamed or removed input, output or secret, or a
different artifact name or keyword) starts a new major instead. In the same
commit, bump every `@v3` inside `.github/workflows/release.yaml` to `@v4`. Then
release it as `v4.0.0` and create the `v4` tag. `v3` stays where it is, so
existing callers are not broken.

### Changes in v3

**The distribution keywords are named after their stores.** Android now ships
to two stores, so a keyword naming the platform no longer says where a build
goes:

| Before (v2) | From v3 |
|---|---|
| `distribute-ios` | `distribute-testflight` |
| `distribute-android` | `distribute-firebase-apk` |

The old names are not aliases. A commit that still uses one fails before
anything builds, with a message naming the new keyword, rather than releasing
without the distribution its author expected.

**Google Play.** `distribute-play` ships an App Bundle to Google Play (see
[Google Play](#google-play)). It needs the new `PLAY_SERVICE_ACCOUNT` secret
and adds the `default-play-track` and `play-release-status` inputs.

To migrate:

1. Change `@v2` to `@v3` in the caller, and in `resolve-flavor@v2` if used.
2. Replace `distribute-ios` and `distribute-android` in pull request
   templates, docs and habits.
3. To use Google Play, pass `PLAY_SERVICE_ACCOUNT`.

Stay on `@v2` until the keywords are switched; `v2` is not moved by v3
releases.

### Changes in v2

**`build-desktop-version` alone now releases.** On `@v1` a commit with
`build-desktop-version` and no `build-version` built desktop at the version
`pubspec.yaml` already held and stopped there: no bump, no tag, no release, and
the artifacts stayed on the workflow run. On `@v2` it is a release like
`build-version`:

- it bumps the patch and the build number, or takes a version you name
  (`build-desktop-version 2.1.0`), and fails early if that version is already
  in `pubspec.yaml` or tagged;
- it commits the bump, tags it and publishes a GitHub release carrying only
  the desktop builds it made (`desktop-macos` / `desktop-windows` still pick
  one); the previous release keeps the iOS and Android files;
- `distribute-ios` / `distribute-android` without `build-version` is now an
  error, since there is no mobile build to ship.

Nothing else changes: mobile is still built only on `build-version`, and a
run with both keywords behaves as on v1.

To migrate, change `@v1` to `@v2` in the caller (and in `resolve-flavor@v1`, if
used). Stay on `@v1` if desktop-only runs must keep building without
releasing; `v1` is not moved by v2 releases.
