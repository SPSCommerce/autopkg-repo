# Patching guidelines

## Build and test

| Command or check | Source | Status | Result |
| --- | --- | --- | --- |
| `autopkg run -v <path to a .pkg.recipe>` | `README.md` (Usage; the path is a placeholder) | **not found** | AutoPkg is not installed here. Running a recipe would also download external software. |

No CI workflow, build file, test suite, or documented build, lint, unit-test, or type-check command is checked in. Their status is **not found**. The documented recipe command was not run. There is no observed clean recipe run or test baseline. On a configured macOS machine, an owner should record the normal recipe result before and after a fix; do not treat the lack of tests as a passing test. (`README.md`; `PostgreSQL/PostgreSQL.pkg.recipe`)

## Benign control and reproduction

A benign control is an unchanged `.pkg.recipe` run that still downloads the expected app and produces the same kind of package, as described in `README.md` and illustrated by `AdobeAcrobatDC/AdobeAcrobatDCUpdate.pkg.recipe`. Run it only in an owner-approved environment; the actual successful output and target version are **UNKNOWN** here.

For a bug in a recipe, reproduce with the affected recipe's input or a controlled copy of the remote response. Show the specific bad `%match%`, downloaded path, signing decision, or generated postinstall content, then show the corrected result without executing an untrusted installer. For a local processor, use controlled values in its `self.env` or a local plist and check documented output variables. For a Jamf import issue, inspect recipe arguments and template resolution without publishing a policy. (`PostgreSQL/PostgreSQL.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`; `Firefox/Firefox.download.recipe`; `AdobeAcrobatDC/MinimumOSExtractor.py`; `AppCleaner/AppCleaner.jss.recipe`)

## Change scope and compatibility

Make the smallest change in the affected recipe, processor, or installer script. Keep the existing XML plist recipe style and Python processor interfaces. Do not refactor unrelated recipes. If adding regression tests, place them beside the affected component; there is no existing test suite to extend. (`Firefox/Firefox.download.recipe`; `Firefox/MozillaURLProvider.py`)

Preserve the documented CLI recipe path and recipe `Identifier`, `ParentRecipe`, `Input`, and `Process` structure unless the fix requires changing them. Preserve package naming and version substitution, processor output keys such as `url` and `version`, and `OS_REQUIREMENTS`/`OS_MINIMUM`/`OS_MAXIMUM` where relevant. Check that signature verification still accepts legitimate vendor releases without broadening trust. No performance baseline is documented; avoid extra downloads or package rebuild steps without explaining them. (`README.md`; `AdobeAcrobatDC/AdobeAcrobatDCUpdates.download.recipe`; `AdobeAcrobatDC/MinimumOSExtractor.py`; `Firefox/Firefox.download.recipe`)

## Reviewer evidence and approval

A pull request should identify the affected recipe and trust boundary, show a safe before/after reproduction with a benign control, and list each test or recipe run with its outcome and environment. Explain any changed signer requirement, download source, package format, importer behavior, or installer script. Do not paste signed URL query strings, credentials, or real secrets. (`ActivePerl/Perl Critic.download.recipe`; `Firefox/Firefox.download.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`)

Changes to authentication, authorization, data stores, deployment, or secrets require owning-team review. This includes Jamf importer settings, policy scope, and installer defaults. Never include or request a real secret. The repository does not define the approval process; it is **UNKNOWN**. (`AppCleaner/AppCleaner.jss.recipe`; `PostgreSQL/PostgreSQL.pkg.recipe`; `README.md`)
