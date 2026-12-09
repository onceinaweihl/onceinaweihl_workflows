# onceinaweihl_workflows

Zentrale GitHub Actions für alle onceinaweihl Flutter-Apps. Jede App bindet die Workflows hier als Reusable Workflows ein — die eigentliche CI/CD-Logik liegt einmal an diesem Ort.

---

## Struktur

```
.github/workflows/
  reusable-ci.yml              # PR-Checks: Lint, Codegen, Tests, Android Build, Security Scan
  reusable-cd.yml              # Release: Build + Sign + Store Upload
  reusable-release-please.yml  # Automatisches Versioning via Conventional Commits
  reusable-release-notes.yml   # Aggregiert Per-PR Release Notes auf den Release-PR
  reusable-security-nightly.yml # Daily Trivy scan, opens GitHub issue on findings

actions/
  setup-core-auth/             # GitHub App Token für onceinaweihl_core

template/
  .github/workflows/
    ci.yml                     # Thin wrapper — kopieren, 3 Werte anpassen
    cd.yml
    release.yml
    release-notes.yml          # Release-Notes-Aggregation wrapper
    security-nightly.yml       # Daily security scan wrapper
  frontend/ios/fastlane/
    Fastfile                   # Lanes, die der iOS-Deploy aufruft
  codemagic.yaml               # iOS-Release auf Codemagic (Schritt 7)
  release-please-config.json
  .release-please-manifest.json
```

---

## Neue App einrichten

### 1. Template-Dateien kopieren

Kopiere den gesamten Inhalt von `template/` in das Root des neuen App-Repos:

```
.github/workflows/ci.yml
.github/workflows/cd.yml
.github/workflows/release.yml
.github/workflows/release-notes.yml
.github/workflows/security-nightly.yml
frontend/ios/fastlane/Fastfile        # nur mit iOS-Deploy, siehe Schritt 6
codemagic.yaml                        # nur mit iOS über Codemagic, siehe Schritt 7
release-please-config.json
.release-please-manifest.json
```

Die Templates referenzieren die Reusable Workflows über einen Release-Tag (`@vX.Y.Z`), nicht über `@main` — Änderungen hier kommen erst mit einem Release und dann per Renovate-PR in die Apps.

### 2. App-spezifische Werte anpassen

In `.github/workflows/ci.yml`:
```yaml
flutter_version: '3.41.4'       # aktuelle Flutter-Version
working_dir: frontend            # Pfad zum Flutter-Projekt
coverage_threshold: 70           # Mindestzahl für Test-Coverage in %
# coverage_exclude: '\.g\.dart$|\.freezed\.dart$'  # Default; Regex auf lcov-Pfade, die nicht zählen
# extra_tests: 'tool/foo_test.dart'  # Tests außerhalb von test/, leerzeichengetrennt
# objectbox_c_version: '5.3.2'       # ObjectBox-Tests laufen statt sich zu überspringen
# objectbox_c_sha256: '<sha256 von objectbox-linux-x64.tar.gz>'
```

In `.github/workflows/cd.yml`:
```yaml
flutter_version: '3.41.4'
working_dir: frontend
android_app_id: de.onceinaweihl.APPNAME   # Package Name aus build.gradle
ios_bundle_id: de.onceinaweihl.APPNAME    # Bundle ID aus Xcode
has_screenshots: true                      # false wenn keine Screenshot-Tests vorhanden
codemagic_app_id: ${{ vars.CODEMAGIC_APP_ID }}  # Pflicht für iOS, siehe Schritt 7
```

In `.github/workflows/security-nightly.yml`:
```yaml
flutter_version: '3.41.4'       # aktuelle Flutter-Version
working_dir: frontend            # Pfad zum Flutter-Projekt
```

In `release-please-config.json`:
```json
"package-name": "APPNAME",
"component": "APPNAME",
"changelog-path": "frontend/CHANGELOG.md"
```

In `.release-please-manifest.json`:
```json
{ ".": "1.0.0" }
```

### 3. Repository-Variablen setzen

Unter **Settings → Secrets and variables → Actions → Variables**:

| Variable | Wert |
|---|---|
| `CORE_ACCESS_APP_ID` | GitHub App ID für onceinaweihl_core Zugriff |
| `DEPLOY_ANDROID_ENABLED` | `true` (auf `false` setzen um Android-Deploy zu pausieren) |
| `DEPLOY_IOS_ENABLED` | `true` (auf `false` setzen um iOS-Deploy zu pausieren) |

### 4. Secrets setzen

Unter **Settings → Secrets and variables → Actions → Secrets**:

**Core Auth**

| Secret | Beschreibung |
|---|---|
| `CORE_ACCESS_APP_KEY` | Private Key der GitHub App für onceinaweihl_core |

**Android**

| Secret | Beschreibung |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Release Keystore, base64-enkodiert |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore-Passwort |
| `ANDROID_KEY_ALIAS` | Key Alias |
| `ANDROID_KEY_PASSWORD` | Key-Passwort |
| `GOOGLE_PLAY_JSON_KEY` | Service Account JSON für Google Play API |

**iOS**

| Secret | Beschreibung |
|---|---|
| `CODEMAGIC_API_TOKEN` | Codemagic → Account settings → API token (Schritt 7) |

Match- und App-Store-Connect-Schlüssel liegen nicht in GitHub, sondern in den Codemagic-Variablengruppen (Kopf der `codemagic.yaml`).

**Wiredash**

| Secret | Beschreibung |
|---|---|
| `WIREDASH_PROJECT_ID` | Wiredash Project ID |
| `WIREDASH_SECRET` | Wiredash Secret |

### 5. Actions-Zugriff auf dieses Repo erlauben

Im App-Repo unter **Settings → Actions → General**:
- "Allow all actions and reusable workflows" **oder**
- "Allow actions created by GitHub, and select non-GitHub actions" + `onceinaweihl/onceinaweihl_workflows` explizit erlauben

### 6. iOS: Fastlane-Lanes bereitstellen

Der Codemagic-Workflow ruft keine Fastlane-Tools direkt auf, sondern Lanes aus `<working_dir>/ios/fastlane/Fastfile` — dieselben, die das lokale `scripts/deploy_ios.sh` nutzen soll, damit ein lokaler und ein Codemagic-Deploy gleich signieren, nummerieren und hochladen. Vorlage: `template/frontend/ios/fastlane/Fastfile`.

| Lane | Wann | Muss |
|---|---|---|
| `sync_certificates` | vor dem Build | Zertifikate und Profile per Match installieren (read-only); vorher `setup_ci`, sonst wartet `codesign` auf CI auf eine Keychain-Freigabe, bis der Job abbricht |
| `next_build_number` | vor dem Build | letzte Build-Nummer aus App Store Connect + 1 als reine Zahl nach `<working_dir>/build/next_build_number` schreiben; die `codemagic.yaml` baut mit `--build-number` = dieser Zahl |
| `beta` | Track ≠ `production` | `build/ios/ipa/*.ipa` zu TestFlight hochladen |
| `release` | Track `production` | IPA hochladen und zur Review einreichen (`force: true`, `precheck_include_in_app_purchases: false` — Precheck kann In-App-Käufe mit API-Key nicht prüfen) |

Die Lanes lesen den API-Key aus `APP_STORE_CONNECT_API_KEY_ID`, `APP_STORE_CONNECT_API_KEY_ISSUER_ID` und `APP_STORE_CONNECT_API_KEY_CONTENT` (Codemagic-Variablengruppe `app_store_connect`); Fastlanes eigene Tools kennen diese Namen nicht, deshalb der Weg über `app_store_connect_api_key` in der Fastfile. Match liest `MATCH_PASSWORD` und `MATCH_GIT_BASIC_AUTHORIZATION`. Daneben braucht `ios/`:

- `Gemfile` (+ `Gemfile.lock`) mit `gem "fastlane"`
- `fastlane/Appfile` mit `app_identifier` und `team_id`
- `fastlane/Matchfile` mit `git_url` und `type("appstore")`
- Release-Signing im Xcode-Projekt: manuell, mit dem Match-Profil `match AppStore <bundle id>`

Die Xcode-Version steht in der `codemagic.yaml` (`environment.xcode`).

Die `release`-Lane (`deliver`) lädt die Metadaten aus `ios/fastlane/metadata/<locale>/` hoch und legt dabei fehlende Lokalisierungen an. Pro Locale gehören deshalb auch `privacy_url.txt` und `support_url.txt` dazu, sonst scheitert die Einreichung zur Review an der neuen Lokalisierung. Der App-Name (`name.txt`) muss im ganzen App Store frei sein, in jeder Sprache. Die TestFlight-Lane lädt keine Metadaten hoch und deckt beides nicht auf.

### 7. iOS über Codemagic

iOS baut ausschließlich auf Codemagic; ein macOS-Runner verbraucht bei privaten Repos zehn Minuten Kontingent pro Minute (Codemagic Free-Plan für persönliche Accounts: 500 M2-Minuten im Monat). Der Job `deploy-ios-codemagic` läuft auf Linux nach dem Test-Gate, startet den Codemagic-Workflow per API und wartet auf das Ergebnis. Ein fehlgeschlagener iOS-Build macht den CD-Lauf rot. Fehlt `codemagic_app_id`, bricht der Job mit einer Fehlermeldung ab, statt still zu überspringen; eine App ohne iOS setzt `DEPLOY_IOS_ENABLED=false`.

1. `template/codemagic.yaml` ins Root des App-Repos kopieren, Flutter-Version und Pfade anpassen.
2. In Codemagic die App anlegen (GitHub-App-Integration auf dem Account, dem das Repo gehört) und die Variablengruppen aus dem Kopf der `codemagic.yaml` anlegen. Werte ohne Anführungszeichen, Schlüssel (`.p8`, PEM) mit echten Zeilenumbrüchen.
3. Im App-Repo unter **Settings → Secrets and variables → Actions**:

   | | Name | Wert |
   |---|---|---|
   | Secret | `CODEMAGIC_API_TOKEN` | Codemagic → Account settings → API token |
   | Variable | `CODEMAGIC_APP_ID` | ID aus der Codemagic-URL der App (`codemagic.io/app/<id>/…`) |

4. In `cd.yml` `codemagic_app_id: ${{ vars.CODEMAGIC_APP_ID }}` setzen. `deploy_ios` bleibt der Schalter, ob iOS ausgeliefert wird. Die Variable enthält nur die ID, nicht die URL.

Ein Tag baut genau diesen Tag, und die `codemagic.yaml` liest den Track daraus: `vX.Y.Z` geht zur Review, `-alpha` und `-beta` nach TestFlight. Ein Hand-Start mit `deploy_ios` baut den Branch und geht nach TestFlight. Generierte Screenshots (`has_screenshots`) erreichen Codemagic nicht. Die `release`-Lane lädt `ios/fastlane/screenshots/` so hoch, wie es im Repo liegt.

---

## Release-Prozess

Der Release läuft vollautomatisch über [Conventional Commits](https://www.conventionalcommits.org/) und [release-please](https://github.com/googleapis/release-please):

```
feat: add dark mode        → Minor-Bump  (1.0.0 → 1.1.0)
fix: crash on startup      → Patch-Bump  (1.0.0 → 1.0.1)
feat!: rewrite auth        → Major-Bump  (1.0.0 → 2.0.0)
chore:, docs:, refactor:   → kein Release
```

**Ablauf:**

1. Commits mit Conventional Commit Messages auf `main` pushen — pro PR die
   `### Release Note (DE/EN)`-Section im PR-Template ausfüllen (oder leer lassen
   für interne PRs)
2. release-please öffnet automatisch einen **Release PR** mit Version-Bump und Changelog
3. `reusable-release-notes.yml` sammelt die Release Notes aller PRs des Releases,
   schreibt sie in `frontend/assets/whats_new/` + die Fastlane-Metadata und
   committet sie auf den Release-PR (Preview-Kommentar listet alles auf).
   Ein `feat`-, `fix`- oder `perf`-PR (außer `fix(deps)`) ohne Release Note
   macht den Check rot; für einen Fix, den Nutzer wirklich nicht bemerken,
   den PR mit `no-release-note` labeln und den Check neu starten
4. Release PR mergen → release-please erstellt einen `v1.1.0`-Tag (Release Notes schon drin)
5. Tag triggert den CD-Workflow → Build + Store Upload

> Setup pro App: `template/.github/workflows/release-notes.yml` kopieren, das
> Aggregations-Script `frontend/tool/aggregate_release_notes.dart` und die
> Release-Note-Section im PR-Template bereitstellen. Details siehe die
> `docs/release-process.md` der App.

**Tracks via Tag-Suffix:**

| Tag | Track |
|---|---|
| `v1.1.0` | Production |
| `v1.1.0-beta.1` | Beta / TestFlight |
| `v1.1.0-alpha.1` | Alpha (Android only) |

---

## Security Scanning

Drei Layer, alle automatisch:

1. **Lokaler Stop-Hook** (in `onceinaweihl/claude-plugins` → `trivy_secrets_on_stop.py`): blockt Secrets, bevor sie überhaupt committed werden. Läuft auf jedem Claude-Turn in Flutter-Projekten.
2. **PR-Gate** (`reusable-ci.yml` → `security-scan` Job): Trivy fs-scan (vuln + secret + misconfig) auf jedem PR. HIGH/CRITICAL blockt den Merge. SARIF wird in den GitHub Security Tab geladen, sofern Code Scanning aktiv ist (private Repos ohne Advanced Security lehnen den Upload ab; der Job läuft trotzdem weiter).
3. **Nightly Scan** (`reusable-security-nightly.yml`): täglich um 04:00 UTC gegen die frisch geladene Trivy-DB. Bei neuen Findings wird ein GitHub Issue geöffnet oder ein bestehendes aktualisiert — kein Build-Fail, damit ein nicht-fixbares Finding nicht permanent `main` rot färbt.

### PR-Gate konfigurieren

Standardmäßig aktiv. Override im App-Wrapper `ci.yml`:

```yaml
# Komplett deaktivieren (z. B. für reine Asset-Repos):
with:
  security_enabled: false

# Strengere Schwelle:
with:
  security_severity: 'MEDIUM,HIGH,CRITICAL'
```

### Nightly Scan einrichten

`template/.github/workflows/security-nightly.yml` 1:1 ins App-Repo kopieren, `flutter_version` und ggf. `working_dir` anpassen. Keine zusätzlichen Secrets nötig — `secrets: inherit` zieht die existierenden GitHub Actions Secrets durch.

Repos ohne Nightly: einfach die Datei weglassen. Es gibt keinen On/Off-Input — das Vorhandensein der Wrapper-Datei *ist* der Schalter.

### `.trivyignore` für bekannte, akzeptierte Findings

Wenn ein HIGH/CRITICAL gemeldet wird, das wir nicht sofort fixen können (transitive Dep ohne Upstream-Fix), ans Repo-Root eine `.trivyignore` mit Erklärung:

```
# CVE-2024-12345 — flutter_local_notifications transitive dep, fixed in 21.x
# Holding at 17.x per docs/dependency-blockers.md; re-check 2026-07
CVE-2024-12345
```

`.trivyignore` immer zusammen mit einem Eintrag in `docs/dependency-blockers.md` setzen, damit der Grund in Code-Reviews sichtbar ist. Volle Doku in `onceinaweihl/claude-plugins` → `flutter-dart` Skill → `references/security.md`.

### Supply-Chain-Pinning

Alle Third-Party-Actions sind auf Commit-SHA gepinnt (`uses: owner/action@<sha> # vX.Y.Z`), nicht auf Tags — im März 2026 wurden bei `aquasecurity/trivy-action` 75 Tags auf malicious Commits umgebogen, und jede Action in `reusable-cd.yml` sieht Signing- und Store-Secrets. Renovate aktualisiert SHA und Versions-Kommentar gemeinsam. **Nicht** auf einen floating Tag zurückwechseln.

Eigene Referenzen (`setup-core-auth`, die Reusable Workflows in `template/`) sind auf den Release-Tag gepinnt. Nach jedem Release hebt Renovate sie per PR auf den neuen Tag; ein Release enthält also die Referenzen des vorherigen. release-please fasst Dateien unter `.github/workflows/` bewusst nicht an: Mit dem `GITHUB_TOKEN` darf es dort nicht schreiben, und der Release-PR käme sonst gar nicht zustande.

### Workflow-Lint

`.github/workflows/lint.yml` läuft auf jedem PR:

- **actionlint** — Syntax, Expressions, shellcheck auf allen `run:`-Blöcken (Konfiguration: `.github/actionlint.yaml`)
- **zizmor** — Security-Audit: Template-Injection, ungepinnte Actions, Token-Scopes, Credential-Persistenz (Konfiguration und begründete Ausnahmen: `zizmor.yml`)

`${{ … }}` gehört nie direkt in einen `run:`-Block — Werte immer über `env:` durchreichen.

---

## PR-Checks

`template/.github/workflows/ci.yml` startet `reusable-ci.yml` nur noch für zwei Fälle:

- **Renovate-PRs** (Branch `renovate/…`): die einzige Änderung, die kein lokales Gate gesehen hat.
- **Hand-Start** über den Actions-Tab (`workflow_dispatch`), etwa vor einem riskanten Merge.

Alle anderen PRs und Pushes prüfen die Claude-Code-Gates aus `onceinaweihl/claude-plugins` lokal: Analyze, Codegen, die Tests zu den Änderungen und Secrets bei jedem Turn, vor jedem Push Codegen und (außer unter Windows) Mutation. Jeder Release läuft außerdem durch das Test-Gate in `reusable-cd.yml`. Der Workflow startet auf jedem PR weiterhin, aber sein Job wird übersprungen und kostet keine Minuten. Die Jobs des Reusable Workflows melden dann gar keinen Status: Verlangt ein Ruleset einen davon, wartet der PR für immer, wie beim `paths-ignore`.

Ein Push auf `develop` startet die Checks nicht mehr. Die Änderung ist dort schon als PR angekommen.

Damit läuft auch der Security Scan aus `reusable-ci.yml` (PR-Gate unter „Security Scanning“) nur noch in diesen beiden Fällen.

## iOS in CI

`reusable-ci.yml` baut kein iOS mehr; `run_ios_build` ist ohne Wirkung und bleibt nur, damit bestehende Caller nicht an einem unbekannten Input scheitern. Er fällt mit dem nächsten Major weg. iOS baut ausschließlich auf Codemagic: Releases über `reusable-cd.yml` (Schritt 7), ein Probebuild per Hand-Start in Codemagic auf dem Branch.
