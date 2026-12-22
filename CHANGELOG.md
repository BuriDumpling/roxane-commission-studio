# Changelog

ROXANE Commission Studio · Windows Desktop Edition

This log covers the Windows share edition, including development builds that may not have a public GitHub release. See [all releases](https://github.com/BuriDumpling/roxane-commission-studio/releases) for available installers and the [installation guide](README.md) for update instructions.

## v1.3.1

This full Windows installer includes the v1.3.0 development build. Users on v1.2.2.2 can upgrade directly by running the v1.3.1 installer once under the same Windows account.

### Installation

- Bundled the Microsoft setup tools for .NET Framework 4.8 and WebView2 Runtime. Missing components require an internet connection and may prompt for permission or a restart.
- Kept Node.js 24 in the installer. Existing users should back up their workspace and quit SHARE before running the installer.

### Updates

- Added an in-app release summary, download size and progress indicator. Choose **立即更新** to install a compatible future release or **稍後提醒** to defer.
- Added checks for the GitHub repository, release author, asset uploader, version, file size and SHA-256 checksums. The installer remains unsigned.
- The installer backs up the existing workspace before switching versions. If the new application fails its startup check, it attempts to restore the previous application version.

### Dashboard

- Aligned all four status icons with the right edge of their captions in **更多總覽**.

## v1.2.2.2

### Fixed

- Google account linking now uses the ROXANE authentication service on Cloudflare Workers. Users can authorise access in their browser without creating a Google Cloud project or downloading a credentials file.
- The desktop app checks the Google account identity before allowing a password reset. Selecting a different account leaves the local password unchanged.

### Upgrade notes

- Back up your studio, quit the share edition from the notification area and run the new installer under the same Windows account.
- Link your Google account while you still know your studio password. Google verification requires an internet connection. It does not synchronise commission records or replace local backups.

## v1.2.2.1

### Changed

- Refined dashboard spacing and the alignment of the recent commissions, calendar and quick actions panels.
- Updated desktop settings switches and the theme selector to match the studio colour scheme.

## v1.2.2

### Added

- Introduced Google account linking and password recovery in the desktop interface. Use v1.2.2.2 for the updated Google authorisation flow.
- Added an optional 30-day signed-in session for personal computers. Locking the studio ends the session.

## v1.2.1.3

### Changed

- Open sender setup automatically when linking a recovery email for the first time.
- Continue to the verification form after saving sender settings, with an option to edit the sender later.

## v1.2.1.2

### Added

- A recovery email row in System Settings with verification status and actions to link, change or remove an address.
- A shortcut to the folder containing the outgoing mail setup utility.

### Changed

- Grouped desktop preferences and update checks together. Account security now has a separate row.

## v1.2.1.1

### Added

- **Remember password** on the sign-in screen. Opt in to let WebView2 offer to save your credentials and fill them in on a later visit.
- **Clear saved password** with a confirmation step. This removes saved password data from the studio’s WebView2 profile without deleting the local account or commission records.

### Changed

- The native title bar now follows the studio’s light or dark theme on supported Windows versions. The standard minimise, maximise and close buttons remain in place.

### Upgrade notes

- Install over the existing Windows edition using the same Windows account. Back up your studio and quit it from the notification area first.
- Turning off **Remember password** stops new save prompts. Use **Clear saved password** to remove a previously saved entry.

## v1.2.1

### Changed

- Moved the studio into a dedicated Windows desktop window built with WPF and WebView2.
- Added a ROXANE taskbar icon and brought window controls and the notification area menu into the same desktop application.
- Opening the same edition again brings the existing window to the front.
- Kept the dark notification area menu, backup and restore actions, and the option to leave the studio running when the window closes.
