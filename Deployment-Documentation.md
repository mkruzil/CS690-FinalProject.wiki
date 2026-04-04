## Overview

Skill Tracker is a **console .NET 8** application. This page describes how to **publish** a release, **zip** it, and how **end users** download and run it without building from source.

---

## Requirements (for building and publishing a release)

- **.NET 8 SDK** (for `dotnet publish` on your machine)

Check:

```
dotnet --version
```

You should see an 8.x SDK.

---

## Creating a release

1. Clone or open the repo and go to the project folder:

```
cd CS690-FinalProject/SkillTracker
```

2. (Optional) Tag the release in git, for example:

```
git tag v3.0.0
git push origin v3.0.0
```

3. Build and publish a folder you can zip and ship:

```
dotnet build -c Release
dotnet publish -c Release -o publish
```

4. Zip the `publish` output (example on macOS/Linux):

```
cd ..
zip -r SkillTracker-v3.0.0.zip SkillTracker/publish/
```

5. Upload the zip to [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases) and describe what changed.

The published folder contains `SkillTracker.dll` and everything needed to run with the `dotnet` host.

---

## Downloading and running a release (end users)

1. Download the latest zip from [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases).
2. Extract it (for example `SkillTracker-v3.0.0.zip`).
3. Open a terminal and `cd` into the extracted **`publish`** folder (the folder that contains **`SkillTracker.dll`**).
4. Run:

```
dotnet SkillTracker.dll
```

The Skill Tracker menu appears. Your data is stored in a **`data`** folder **next to** `SkillTracker.dll` (created automatically when you save data).

---

## What users need installed

- **.NET 8** runtime (or SDK). If the release was built for **portable** `publish`, the same major version of .NET that you used to publish should be installed on the user’s machine.

Install from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) if `dotnet` is missing.

---

## Troubleshooting

| Issue | What to try |
| --- | --- |
| `dotnet: command not found` | Install .NET 8 from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) and ensure `dotnet` is on your PATH. |
| Wrong folder | Run `dotnet SkillTracker.dll` from the folder that **contains** `SkillTracker.dll` (usually `publish` inside the zip). |
| Data lost | Data lives in `data/` next to the DLL; back up that folder before moving or deleting the app folder. |
