# Build, package and publish Solemate Kicks 1.0.1

**Release operator:** Angelie Opon, Project Lead. Confirm source distribution rights, instructor access and publication permission before releasing the project for Client A.

## Build and verify on Windows

From an approved App checkout, open a Developer PowerShell with the .NET Framework 4.7.2 targeting pack.

~~~powershell
.\build\build-installer.ps1 -ExpectedVersion 1.0.1
.\verification\verify-create-only.ps1
.\verification\verify-release.ps1
.\build\test-installer.ps1
Get-FileHash .\dist\SolemateKicks-Setup-v1.0.1.exe -Algorithm SHA256
~~~

Use the [current setup verification sheet](../04-Testing/Create-Only-Setup.md) for the clean Windows trial. An independent rebuild produces its own checksum. Use the notes and sidecar generated for the binary being submitted.

## Prepare the two anonymous repositories

Use the approved, anonymous single-commit handover snapshots. Before pushing, inspect their tracked files and Git history, including tags. Previous local development history and source analysis are private. Keep identity details, signed agreements, contact information, retailer artwork and unredacted evidence out of published objects. The repository names are SolemateKicks-App and SolemateKicks-Docs. Their intended owner is raineexxx.

If no reviewed handover repositories are available, export only the tracked anonymous commit of each local repository with `git archive --format=zip -o <fresh-snapshot.zip> HEAD`. Expand each into its own empty folder, inspect the contents, and initialize a new main branch there. Configure only the authorized destination and commit the reviewed snapshot. Work with the remote owner if the destination already contains history.

In each reviewed handover repository, run the following commands separately.

~~~powershell
git status --short
git log --oneline --all
git remote -v
git push -u origin main
~~~

## Publish the installer

In the anonymous App repository, push the reviewed v1.0.1 tag. The tag workflow builds and publishes a fresh installer and its corresponding checksum.

~~~powershell
if (-not (git tag --list v1.0.1)) { git tag -a v1.0.1 -m "Solemate Kicks v1.0.1" }
git push origin v1.0.1
gh release view v1.0.1 --repo raineexxx/SolemateKicks-App
~~~

For manual publication, use the reviewed local installer and its matching notes and checksum. Confirm the tag exists remotely and the workflow is disabled or unavailable. Copy approved release assets to dist in the anonymous App checkout if necessary.

~~~powershell
gh release create v1.0.1 .\dist\SolemateKicks-Setup-v1.0.1.exe .\dist\SolemateKicks-Setup-v1.0.1.exe.sha256 --repo raineexxx/SolemateKicks-App --verify-tag --title "Solemate Kicks v1.0.1" --notes-file .\dist\Release-Notes-v1.0.1.md
gh release view v1.0.1 --repo raineexxx/SolemateKicks-App --json url,assets
~~~

Alternatively, use GitHub Releases → Draft a new release. Select the reviewed v1.0.1 tag, paste the matching release notes, attach the EXE and checksum, and publish. Download the asset using an account with instructor-level access and verify its SHA-256. Record the actual release URL.
