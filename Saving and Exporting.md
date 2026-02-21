# Saving and Exporting

This page describes best practices for saving and exporting methods. In general, version control and backups are the highest-priority controls.

## Saving

### Folder Structure

Save methods, custom libraries, and labware in their respective Hamilton directory folders. Group project-specific files in project subfolders. Keep simulation assets and archived drafts in clearly labeled subfolders.

### File Naming

All method names should include a version suffix in the format `MethodName_v1.1`.

- The first number is the major revision (for significant release-level changes).
- The second number is the minor revision (for development and incremental edits).

Use generic, shareable naming that describes the application instead of company-specific names. When creating a new version, move older versions to an archive folder.

For new labware definitions, follow default labware naming style (manufacturer prefix + concise descriptor). Put detailed metadata (for example part number) in the description field.

For larger projects, use a git repository for collaboration and version control where feasible.

### Installation Folder

Maintain all files required to recreate the system setup in the default Hamilton installation directory under a subfolder named `Hamilton Software and Manuals`.

- Store installers for main software, libraries, and drivers.
- Store electronic manual copies.
- Periodically export method files to this folder during development.
- Add a desktop shortcut to this folder for faster recovery/migration workflows.

## Exporting

Export methods as `*.pkg` and include original Hamilton files during export. Include required dependencies and file paths so imports run correctly on target systems.

![Page 26 Image](image/venus_best_practices_p026_img001.png)

Export to local drives first, then copy to shared/network drives. Direct export to network shares can corrupt files. Keep backups of files that may not export reliably (for example some liquid classes) in their native editors.