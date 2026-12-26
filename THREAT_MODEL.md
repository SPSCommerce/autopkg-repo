# Threat model — draft for the owning team to review

## Purpose and location

This repository contains AutoPkg recipes for macOS third-party patching. The README tells an engineer to clone the repository onto a machine and run a `.pkg.recipe` with AutoPkg. Recipe files also download software and can build packages or import them into Jamf. The exact production runner and deployment process are **UNKNOWN**. (`README.md`; `PostgreSQL/PostgreSQL.pkg.recipe`; `AppCleaner/AppCleaner.jss.recipe`)

## Entry points

- The documented CLI entry is `autopkg run -v` with a path to a `.pkg.recipe`. The recipe set includes `.download.recipe`, `.pkg.recipe`, and `.jss.recipe` files under application directories. AutoPkg executes each recipe's `Process` array and any `ParentRecipe`. Examples: `Firefox/Firefox.download.recipe`, `PostgreSQL/PostgreSQL.pkg.recipe`, `AppCleaner/AppCleaner.jss.recipe`; see `README.md`.
- Directly executable local processors expose `execute_shell()` and `main()`: `AdobeAcrobatDC/AdobeAcrobatDcUpdateInfoProvider.py`, `AdobeAcrobatDC/MinimumOSExtractor.py`, `AdobeAcrobatPro/AdobeAcrobatProUpdateInfoProvider.py`, and `Firefox/MozillaURLProvider.py`. The recipes invoke these processors by name, for example `AdobeAcrobatDC/AdobeAcrobatDCUpdates.download.recipe` and `Firefox/Firefox.download.recipe`.
- Package installation can execute `OpenJDK16/Scripts/preinstall` and the generated `Scripts/postinstall` in `PostgreSQL/PostgreSQL.pkg.recipe`. The latter invokes the bundled vendor installer in unattended mode.
- No HTTP route, server handler, queue consumer, scheduled job, or repository CI workflow is present in the checked-in files. Whether external schedulers or pipelines invoke the recipes is **UNKNOWN**.

## Inputs and uses

- A local operator or override can set recipe `Input` values. `MAJOR_VERSION` reaches the Adobe update URL provider; `RELEASE` and `LOCALE` reach the Mozilla provider; `NAME` affects download or package names. (`AdobeAcrobatDC/AdobeAcrobatDCUpdates.download.recipe`; `Firefox/Firefox.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`)
- Remote pages, appcasts, release metadata, manifests, and downloaded archives are outside repository control. `URLTextSearcher` puts page matches in `%match%`, which becomes a URL and file path and, in PostgreSQL, part of a generated postinstall script. (`PostgreSQL/PostgreSQL.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`; `MySQLWorkbench/MySQLWorkbench.download.recipe`; `PgAdmin4/pgAdmin4.download.recipe`) `SparkleUpdateInfoProvider` uses the Xmplify appcast. (`Xmplify/Xmplify.download.recipe`)
- Downloaded apps, packages and archives become inputs to signature checks, unpackers, version readers, and package builders. (`Firefox/Firefox.download.recipe`; `AmazonCorrettoJDK/AmazonCorrettoJDK11.pkg.recipe`; `AdobeAcrobatDC/AdobeAcrobatReaderDC.pkg.recipe`)
- Local plist paths and mounted disk images feed `MinimumOSExtractor`; their `LSMinimumSystemVersion` values influence `OS_REQUIREMENTS`, `OS_MINIMUM`, and `OS_MAXIMUM`. (`AdobeAcrobatDC/MinimumOSExtractor.py`; `AdobeAcrobatDC/AdobeAcrobatReaderDC.pkg.recipe`)
- Jamf recipe inputs name policy and group templates, categories, and icons. Their template content and the operator's local AutoPkg preferences are outside this repository. (`AppCleaner/AppCleaner.jss.recipe`; `Angry IP Scanner/Angry IP Scanner.jss.recipe`; `Azure Data Studio/Azure Data Studio.jss.recipe`; assessment)
- Contributors can change recipe steps and local processor code if their changes are accepted. A recipe can therefore change download, verification, package, or import behavior. (`Firefox/Firefox.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`; `AppCleaner/AppCleaner.jss.recipe`)

## Trust boundaries and decisions

- Remote metadata and binaries cross into local AutoPkg execution. `CodeSignatureVerifier` is an integrity decision in many download recipes, but its requirement differs by recipe; it is not an authentication check on the person running a recipe. (`Firefox/Firefox.download.recipe`; `DbVisualizer 13 (Intel)/DbVisualizer.download.recipe`; `PostgreSQL/PostgreSQL.download.recipe`)
- Parent recipes and processors can live outside this repository. Review their behavior before treating their output as trusted. (`AmazonCorrettoJDK/AmazonCorrettoJDK11.pkg.recipe`; `AppCleaner/AppCleaner.jss.recipe`)
- Local recipe execution crosses into package creation, and installation crosses into installer scripts. PostgreSQL's generated postinstall runs the vendor installer; Corretto's package request assigns root/wheel ownership. (`PostgreSQL/PostgreSQL.pkg.recipe`; `AmazonCorrettoJDK/AmazonCorrettoJDK11.pkg.recipe`)
- `JSSImporter` crosses from the packaging machine into Jamf, using credentials described in the assessment as held in local AutoPkg preferences. The policy and smart-group template files are not checked in. This repository does not show a user authorization gate for an import. (`AppCleaner/AppCleaner.jss.recipe`; `Angry IP Scanner/Angry IP Scanner.jss.recipe`; `Azure Data Studio/Azure Data Studio.jss.recipe`; assessment)
- Who can edit recipes, run AutoPkg, install packages, or approve Jamf changes is **UNKNOWN**. (`README.md`)

## Assets

- Downloaded third-party apps, archives, and macOS packages; package names, versions, installer scripts, and signature requirements. (`Firefox/Firefox.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`)
- Jamf packages, policies, groups, categories, and scope as defined by external templates. (`AppCleaner/AppCleaner.jss.recipe`; assessment)
- Jamf Classic API credentials in local AutoPkg preferences, by name only. (`AppCleaner/AppCleaner.jss.recipe`; assessment)
- The packaging machine, installed macOS systems, and root-owned package contents or installer execution. (`README.md`; `PostgreSQL/PostgreSQL.pkg.recipe`; `AmazonCorrettoJDK/AmazonCorrettoJDK11.pkg.recipe`)

## Known weaknesses to investigate

These are assessment findings, **not all confirmed live**. The severity labels are from that assessment; references point to the affected repository material. Do not copy URL query strings or credential values into reports.

- **Medium — Committed expiring signed download URL with embedded access-key identifier and request signature.** `ActivePerl/Perl Critic.download.recipe` (`URLDownloader` URL).
- **Medium — PostgreSQL unattended root installer lacks explicit password, data-directory and listener options.** `PostgreSQL/PostgreSQL.pkg.recipe` (`FileCreator` postinstall).
- **Medium — Public commit metadata reveals staff and team identity.** Repository commit history (assessment); related team and import naming is visible in `README.md` and `AppCleaner/AppCleaner.jss.recipe`. Historical extent is **UNKNOWN** from a shallow checkout.
- **Medium — Scraped page text reaches URLs, paths, and a root postinstall script.** `PostgreSQL/PostgreSQL.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`; `PgAdmin4/pgAdmin4.download.recipe`; `MySQLWorkbench/MySQLWorkbench.download.recipe`.
- **Medium — Firefox and ESR signing requirement accepts an overly broad signing branch.** `Firefox/Firefox.download.recipe`; `FirefoxESR/FirefoxESR.download.recipe`.
- **Low — DbVisualizer verification uses the requirement `always`.** `DbVisualizer 13 (Intel)/DbVisualizer.download.recipe`; `DbVisualizer 13 (M1)/DbVisualizer.download.recipe`.
- **Low — Documented manual packaging has no recorded build provenance or package signing.** `README.md` (usage); `PostgreSQL/PostgreSQL.pkg.recipe` (`PkgCreator`). Whether an external pipeline adds controls is **UNKNOWN**.
- **Low — Three Jamf import recipes depend on an assessed unmaintained external importer.** `AppCleaner/AppCleaner.jss.recipe`; `Angry IP Scanner/Angry IP Scanner.jss.recipe`; `Azure Data Studio/Azure Data Studio.jss.recipe`.
- **Low — Corretto 8 and 11 build packages from scraped tarballs via external parent recipes without local integrity verification.** `AmazonCorrettoJDK/AmazonCorrettoJDK8.pkg.recipe`; `AmazonCorrettoJDK/AmazonCorrettoJDK11.pkg.recipe`.
- **Low — Jamf policy and group templates are absent from the repository.** `AppCleaner/AppCleaner.jss.recipe`; `Angry IP Scanner/Angry IP Scanner.jss.recipe`; `Azure Data Studio/Azure Data Studio.jss.recipe`.
- **Low — Xmplify reads its appcast over HTTP, allowing version selection in transit.** `Xmplify/Xmplify.download.recipe`.
- **Informational — Pinned download URLs can leave recipes on old releases.** `VirtualBox/VirtualBox.download.recipe`; `Python Launcher/Python Launcher.download.recipe` (assessment counts 21 such recipes).

## Scope and assumptions

This model covers checked-in recipes, local processors, and installer scripts, not the implementation of AutoPkg, external parent recipes, Jamf, vendor sites, or local preference files. External template content, live reachability of assessed attack paths, production schedules, signing and installation policy, and owners' review process are **UNKNOWN**. The assessment did not establish live reachability for every finding.
