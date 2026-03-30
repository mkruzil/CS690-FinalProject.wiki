## Overview

Skill Tracker is a console .NET 8 application. This page describes how to publish a release and to download and run it.

---

## Requirements (for building a release)

- **.NET 8 SDK**

Check:

```
dotnet --version
```

---

## Creating a release

1. Clone or open the repo and go to the project folder:
   ```
   cd CS690-FinalProject/SkillTracker
   ```
2. Tag the release, for example:
   ```
   git tag v2.0.0
   git push origin v2.0.0
   ```
3. Build:
   ```
   dotnet build -c Release
   ```
4. Publish a folder you can zip and ship:
   ```
   dotnet publish -c Release -o publish
   ```
5. Zip the output (example):
   ```
   zip -r SkillTracker-v2.0.0.zip publish/
   ```
6. Upload the zip to [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases) and describe what changed.

---

## Downloading and running a release

1. Download the latest zip from [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases).
2. Extract it (for example `SkillTracker-v2.0.0.zip`).
3. Open a terminal and `cd` into the extracted `publish` folder (the folder that contains `SkillTracker.dll`).
4. Run:
   ```
   dotnet SkillTracker.dll
   ```

The Skill Tracker menu appears. Data is stored in a `data` folder in the same directory as the DLL.

---

## Troubleshooting

| Issue | What to try |
| --- | --- |
| `dotnet: command not found` | Install .NET 8 from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download). |