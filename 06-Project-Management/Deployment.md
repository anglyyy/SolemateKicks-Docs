# Deployment reference · published Solemate Kicks v1.0.0

**Release operator:** Angelie Opon, Project Lead. Confirm source distribution rights, instructor access and publication permission before releasing the project for Client A.

## Published installer

From an approved App checkout, open a Developer PowerShell with the .NET Framework 4.7.2 targeting pack.



Published file: SolemateKicks-Setup-v1.0.0.exe. SHA-256: 993ff8dd389988ea901a98987a6390b38d609dc7b457ff79adb5fcb26e082294. Verify the downloaded file against its attached checksum. Record clean Windows VM results separately.

## Prepare the two anonymous repositories

Use the approved, anonymous single-commit handover snapshots. Before pushing, inspect their tracked files and Git history, including tags. Previous local development history and source analysis are private. Keep identity details, signed agreements, contact information, retailer artwork and unredacted evidence out of published objects. The repository names are SolemateKicks-App and SolemateKicks-Docs. Their intended owner is anglyyy.

If no reviewed handover repositories are available, export only the tracked anonymous commit of each local repository with `git archive --format=zip -o <fresh-snapshot.zip> HEAD`. Expand each into its own empty folder, inspect the contents, and initialize a new main branch there. Configure only the authorized destination and commit the reviewed snapshot. Work with the remote owner if the destination already contains history.

In each reviewed handover repository, run the following commands separately.

~~~powershell
git status --short
git log --oneline --all
git remote -v
git push -u origin main
~~~

## Publish the installer

In the anonymous App repository, push the reviewed v1.0.0 tag. The tag workflow builds and publishes a fresh installer and its corresponding checksum.

~~~powershell
if (-not (git tag --list v1.0.0)) { git tag -a v1.0.0 -m "Solemate Kicks v1.0.0" }
git push origin v1.0.0
gh release view v1.0.0 --repo anglyyy/SolemateKicks-App
~~~

For manual publication, use the reviewed local installer and its matching notes and checksum. Confirm the tag exists remotely and the workflow is disabled or unavailable. Copy approved release assets to dist in the anonymous App checkout if necessary.

~~~powershell
gh release create v1.0.0 .\dist\SolemateKicks-Setup-v1.0.0.exe .\dist\SolemateKicks-Setup-v1.0.0.exe.SHA-256 --repo anglyyy/SolemateKicks-App --verify-tag --title "Solemate Kicks v1.0.0" --notes-file .\dist\RELEASE-v1.0.0.md
gh release view v1.0.0 --repo anglyyy/SolemateKicks-App --json url,assets
~~~

Alternatively, use GitHub Releases → Draft a new release. Select the reviewed v1.0.0 tag, paste the matching release notes, attach the EXE and checksum, and publish. Download the asset using an account with instructor-level access and verify its SHA-256. Record the actual release URL.
