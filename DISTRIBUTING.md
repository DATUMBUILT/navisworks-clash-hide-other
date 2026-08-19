# Distributing DATUMBUILT Clash Tools

## Ready-to-install ZIP

The release ZIP under `distribution` is intended for Navisworks users. They do not need Visual Studio.

1. Send the ZIP to the recipient.
2. The recipient extracts the entire ZIP.
3. They close Navisworks Manage 2027.
4. They double-click `Install.cmd`.
5. They restart Navisworks Manage 2027.

## Publishing on GitHub

Create a repository and upload the source files, excluding the paths listed in `.gitignore`. Create a GitHub Release tagged `v1.0.0` and attach the ready-to-install ZIP as a release asset.

Before making the repository public, choose and add a software license. Without a license, others may view the public source but do not automatically receive permission to reuse or redistribute it.

Do not add Autodesk DLL files to the repository or release. The project references them from each developer's local Navisworks installation.
