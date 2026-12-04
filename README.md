# Vengeance Scoop bucket

Install [Vengeance](https://github.com/VengeanceUtilities/VengeanceDesktop) with Scoop.

```powershell
scoop bucket add vengeance https://github.com/VengeanceUtilities/scoop-bucket
scoop install vengeance
```

Update with `scoop update vengeance`. Uninstall with `scoop uninstall vengeance`.

## Why Scoop instead of the installer

Files downloaded by Scoop do not carry the Mark-of-the-Web, so Windows SmartScreen
does not show the "Unknown publisher" prompt. Updates are also handled by Scoop
instead of the in-app updater.

The manifest is generated from `packaging/scoop/vengeance.json` in the main repository
and is updated by hand for each release.