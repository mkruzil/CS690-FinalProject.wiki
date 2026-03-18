# Deployment Guide

## Overview

The Skill Tracker application is a console-based .NET application that allows users to manage skills, goals, and activities. This guide explains how to build and publish a release. You should have the source code already (see the Development documentation for cloning the repository).

---

## Requirements

- .NET 8 SDK (for building and publishing)

Verify installation with:

```bash
dotnet --version
```

---

## Creating a Release

To build and publish a release for distribution:

1. Navigate to the project: `cd CS690-FinalProject/SkillTracker`
2. Tag the release: `git tag v1.0.0`
3. Push the tag: `git push origin v1.0.0`
4. Build: `dotnet build`
5. Publish: `dotnet publish -c Release -o publish`
6. Create zip: `zip -r SkillTracker-v1.0.zip publish/`
7. Upload the zip to the [GitHub release](https://github.com/mkruzil/CS690-FinalProject/releases)

---

## Downloading a Release

To download and run a release:

1. Download the latest release from [GitHub Releases](https://github.com/mkruzil/CS690-FinalProject/releases).
2. Extract the zip file (e.g., `SkillTracker-v1.0.zip`).
3. Open a terminal window and navigate to the extracted `publish` folder.
4. Run the application:

```bash
dotnet SkillTracker.dll
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `dotnet: command not found` | Install the .NET 8 SDK from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) |
