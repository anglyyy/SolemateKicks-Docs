# Build, package and publish · release operator guide

**Owner:** Opon, Angelie, Project Lead. Source license selection and rights for external distribution require the team’s confirmation. Keep private signatory material outside both repositories. The existing development branch is the provenance reference. The two new submission repositories are separate destinations.

## 1. Check and build the candidate

Run from the App repository root using Developer PowerShell, the .NET Framework 4.7.2 targeting pack and MSBuild with SLNX support.

```powershell
git status --short
msbuild .\src\SolemateKicksDB.slnx /t:Build /p:Configuration=Release /v:minimal
.\build\build-installer.ps1 -ExpectedVersion 1.0.0
.\verification\verify-release.ps1 -CaptureForms
Get-FileHash -Algorithm SHA256 .\dist\SolemateKicks-Setup-v1.0.0.exe
```

Check the installer version, its checksum file and release notes refer to the same build. A rebuild may yield a different executable digest. Record the actual release digest after the final build. Execute the App repository’s `installer/README.md` clean-VM worksheet on a fresh supported Windows installation. Test normal-user launch and prerequisite elevation separately. Preserve an existing sentinel through uninstall/keep/reinstall. Never target live store data for a repair or deletion test.

## 2. Populate both course repositories

An authorized account for `raineexxx` creates the repositories with the chosen visibility and grants instructor access. The local clones have intended origin URLs. Do not push either submission over the team's original `Solemate` branch. From their common parent:

```powershell
git -C SolemateKicks-App remote -v
git -C SolemateKicks-Docs remote -v
git -C SolemateKicks-App push -u origin main
git -C SolemateKicks-Docs push -u origin main
```

If a destination already contains history, review it and integrate deliberately before pushing. Avoid force-pushing. Include genuine student commits and preserve the provenance of assisted work.

## 3. Publish by tag or manually

From the App repository, push the reviewed commits first. With the tag workflow enabled, a tag push builds and publishes its own binary and checksum. Match the release to that workflow’s artifact:

```powershell
if (-not (git tag --list v1.0.0)) { git tag -a v1.0.0 -m "Solemate Kicks v1.0.0" }
git push origin v1.0.0
gh release view v1.0.0 --repo raineexxx/SolemateKicks-App
```

For the manual path, ensure the tag exists remotely and there is no release with the same tag. Use this path when the publish workflow is disabled or unavailable. Place the release notes corresponding to the locally verified binary in `dist/Release-Notes-v1.0.0.md`.

```powershell
gh release create v1.0.0 .\dist\SolemateKicks-Setup-v1.0.0.exe .\dist\SolemateKicks-Setup-v1.0.0.exe.sha256 --repo raineexxx/SolemateKicks-App --verify-tag --title "Solemate Kicks v1.0.0" --notes-file .\dist\Release-Notes-v1.0.0.md
gh release view v1.0.0 --repo raineexxx/SolemateKicks-App --json url,tagName,assets
```

**GitHub web alternative.** Open the App repository → Releases → Draft a new release. Select `v1.0.0` at the reviewed commit, enter the title and matching notes, attach the EXE and SHA-256 file and publish. Download the published installer into an empty directory and compare its SHA-256 with the release entry. Record the actual URL in the course submission. [GitHub CLI release reference](https://cli.github.com/manual/gh_release_create)

## 4. Handover

Record both repository links, the release URL, checksum and test evidence. Verify access from an instructor account or authorized browser session. Give the owner the operator manual and unsigned UAT checklist, and file only authentic approval evidence after review.
