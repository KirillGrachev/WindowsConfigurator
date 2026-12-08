# Configuration

The configurator reads `config/config.json` or `config/config.yaml` /
`config/config.yml` and validates it against `config/config.schema.json`
**before** any system change. YAML uses the same schema; the schema itself
remains JSON. The schema is the only source of defaults: a minimal
configuration can contain just the required sections.

YAML support covers nested mappings/sequences, flow collections (`[]`, `{}`),
comments, quoted strings and scalars. Anchors/aliases and block scalars (`|`,
`>`) are not supported; use quoted values instead. Keep `config.schema.json`
next to the YAML file, or pass `-SchemaPath` explicitly.

Required sections: `Meta`, `Activation`, `AppsToInstall`, `SignatureSettings`.

Validate a configuration with:

```powershell
.\Configure-Windows.ps1 -ValidateConfig
.\Configure-Windows.ps1 -ValidateConfig -ConfigPath D:\cfg\prod.json
```

Exit codes: `0` — valid, `2` — schema errors (the message includes the field path
and the failed rule).

## Metadata

```json
"Meta": {
  "Version": "2.1.42",
  "IsTestData": false,
  "Environment": "PROD",
  "CompanyName": "Example Company",
  "Maintainer": "it@example.com",
  "Description": "Base Windows 10/11 setup"
}
```

`IsTestData: true` enables warnings and blocks activation with a test GVLK key.
`Environment: TEST` additionally marks the configuration as non-production.

## General

```json
"General": {
  "DefaultSteps": ["Activation", "AppRemoval", "Installation", "Desktop", "Taskbar", "Autostart", "Power", "NumLock"],
  "StepDelaySeconds": 2,
  "RequireAdministrator": true,
  "ConfirmImpact": "Medium",
  "StopOnFirstFailure": false
}
```

`DefaultSteps` is used by `-RunAll`. `StopOnFirstFailure: true` stops the run
after the first failed step. `AppxPackages` is intentionally not in
`DefaultSteps`; install Appx packages through menu item 13.

## Logging

```json
"Logging": {
  "Level": "Info",
  "FilePath": "%SystemRoot%\\Temp\\WindowsConfigurator\\configurator.log",
  "RetentionDays": 30,
  "WriteToConsole": true
}
```

Levels: `Debug`, `Info`, `Warn`, `Error`, `Fatal`, `None`. Secret values are
masked in the log.

## Environment

```json
"Environment": {
  "PowerSkipComputerNamePatterns": ["^PC-W\\d+$"],
  "MinimumSupportedBuild": 19045,
  "UserProfilesRoot": "%SystemDrive%\\Users"
}
```

`PowerSkipComputerNamePatterns` contains regex patterns for computers where the
power step is skipped. `MinimumSupportedBuild` prevents running on an unsupported
Windows build. `UserProfilesRoot` is used to locate the target user profile.

## Secrets

```json
"Secrets": {
  "Provider": "Plain",
  "EnvironmentVariablePrefix": "WC_",
  "DpapiStorePath": "",
  "BlockTestDataSecrets": true
}
```

Providers:

- `Plain` — the value is stored in JSON (only for non-secret data);
- `Environment` — the value is read from an environment variable with the
  configured prefix;
- `Dpapi` — the value is decrypted from a file created by
  `tools/New-EncryptedSecret.ps1` (bound to the user or machine).

A secret reference:

```json
"KmsClientKey": { "$secret": "env:WC_KMS_KEY" }
"KmsClientKey": { "$secret": "dpapi:C:\\Secrets\\kms.bin" }
```

## Activation

```json
"Activation": {
  "Enabled": true,
  "KmsClientKey": { "$secret": "env:WC_KMS_KEY" },
  "KmsServer": "kms.example.local",
  "KmsPort": 1688,
  "SlmgrPath": "%SystemRoot%\\System32\\slmgr.vbs",
  "ScriptHost": "cscript.exe",
  "DelayBetweenCommandsSeconds": 2,
  "BlockTestDataKey": true,
  "RetryCount": 2,
  "RetryDelaySeconds": 5
}
```

The step runs `slmgr /ipk`, `/skms` and `/ato`. With `BlockTestDataKey: true`, a
test GVLK key is rejected even in TestMode.

## Application deployment

```json
"Deployment": {
  "AppsRepositoryRoot": "\\\\fileserver.example.local\\Deploy$\\Apps",
  "MsiExecPath": "msiexec.exe",
  "CommandInterpreter": "cmd.exe",
  "InstallerRetryCount": 3,
  "InstallerLockWaitSeconds": 300,
  "InstallerLockCheckIntervalSeconds": 5,
  "SuccessExitCodes": [0, 3010],
  "RetryExitCodes": [1618],
  "AlreadyInstalledExitCodes": [1638],
  "NetworkErrorExitCodes": [53, 67, 1219, 1222, 2250],
  "NetworkRetryDelaySeconds": 10,
  "NetFx3FeatureName": "NetFx3",
  "NetFx3SourceTemplate": "{AppsRepositoryRoot}\\NETFramework35\\{VersionLabel}\\sxs",
  "DismExecutable": "dism.exe"
}
```

Path tokens:

- `{AppsRepositoryRoot}` — the application repository root;
- `{VersionLabel}` — the Windows version label from `WindowsVersions`;
- `{InstallPath}` — the application installation path;
- `{UserName}` — the target user name.

`SuccessExitCodes` completes an installation, `RetryExitCodes` waits for another
installer to unlock, and `AlreadyInstalledExitCodes` (default `1638`) marks a
product as already installed and skips it. `NetworkErrorExitCodes` (default `53`,
`67`, `1219`, `1222`, `2250`) are transient network failures: the installation is
retried after `NetworkRetryDelaySeconds`. Batch installers on a UNC path are run
through `pushd`/`popd` so `cmd.exe` gets a valid working directory and keeps the
network connection (this is what prevents Office Deployment Tool exit code
`2250`). Known failures include a hint in the report: `1603` points to the
installer log, `2250` to the lost network connection, and DISM `0x800F081F` points
to `SourcePath`/`NetFx3SourceTemplate`, UNC access and the `sxs` version.

For MSI installs, WindowsConfigurator adds `/l*v` with a unique per-attempt log
under `InstallerLogs` next to the main configurator log (or under
`%ProgramData%\WindowsConfigurator` when file logging is disabled), unless the
application arguments already contain `/l...` or `/log`. The failure report prints
the log path. `1603` remains a failure: it is a generic MSI fatal error and must
not be added to `SuccessExitCodes`. Inspect the MSI log for `Return value 3`,
pending reboot, permissions, antivirus interference, or a conflicting version.

Batch installers are launched with `cmd /d` (AutoRun disabled). UNC batches use
`pushd`/`call`/`popd` and terminate the outer `cmd /c` with `exit`, preserving the
batch exit code. `Terminate batch job (Y/N)?` is a CMD interruption prompt, not an
application uninstall prompt; it can still appear if the user presses Ctrl+C or a
vendor batch explicitly raises a console control event.

## Built-in application removal

```json
"AppsToRemove": {
  "Bloatware": ["*Microsoft.BingWeather*"],
  "Games": ["*Microsoft.MicrosoftSolitaireCollection*"]
},
"ProvisionedAppFilters": ["*Microsoft.WindowsFeedbackHub*"],
"RemoveWebExperience": true
```

`AppsToRemove` can be a flat list or categories; categories are also exposed as
`AppsToRemoveByCategory`. `ProvisionedAppFilters` removes provisioned packages.
`RemoveWebExperience` removes Windows Web Experience components.

Most provisioned apps are bundles. `Remove-AppxPackage -AllUsers` must receive the
bundle package (`..._neutral_~_...`), not the per-architecture Main package
(`..._x64__...`); otherwise it fails with the misleading `0x80073D19`
`ERROR_DEPLOYMENT_BLOCKED_BY_USER_LOG_OFF` ("the user has logged off") even when
nobody logged off. The step queries packages with
`-PackageTypeFilter Main, Framework, Bundle, Resource` and prefers the bundle, so
bundled apps are removed for all users. A residual `0x80073D19` is reported as
`DeferredRemovals` (Info), not a step problem: the provisioned copy is removed
separately and the app will not reach new users.

Packages marked `NonRemovable` (for example
`Microsoft.XboxGameCallableUI`) are Windows system components and cannot be
removed per user. The step skips them with an explicit Info message and does not
attempt `Remove-AppxPackage`, so no misleading `0x80073D19`/deprovision result is
logged. They remain on the system by Windows design.

Classic applications:

```json
"LegacyAppsToRemove": [
  {
    "Name": "Skype Desktop",
    "PathToUninstaller": "C:\\Program Files (x86)\\Microsoft\\Skype for Desktop\\unins000.exe",
    "PathToExe": "C:\\Program Files (x86)\\Microsoft\\Skype for Desktop\\Skype.exe",
    "Processes": ["Skype", "SkypeApp"],
    "UninstallerArguments": "/silent",
    "RemoveFolder": true
  }
]
```

## Application installation

```json
"AppsToInstall": [
  {
    "Name": "Microsoft Office 2024",
    "Type": "MSI",
    "InstallerPath": "{AppsRepositoryRoot}\\Office\\setup.msi",
    "TransformPath": "{AppsRepositoryRoot}\\Office\\1049.mst",
    "Arguments": "/qn /norestart",
    "ProductCode": "{GUID}",
    "InstallPath": "C:\\Program Files\\Microsoft Office",
    "Retries": 3,
    "PostInstall": [
      { "InstallerPath": "{AppsRepositoryRoot}\\Office\\postinstall.cmd", "Arguments": "/Q" }
    ],
    "CopyFiles": [
      { "Source": "{AppsRepositoryRoot}\\Office\\template.dotx", "Destination": "{InstallPath}\\Templates\\template.dotx" }
    ]
  }
]
```

Types:

| `Type` | Installation | Required fields |
| --- | --- | --- |
| `MSI` | `msiexec /i` plus arguments | `InstallerPath` |
| `Executable` | direct EXE launch | `InstallerPath` |
| `Batch` | `cmd /c` | `InstallerPath` |
| `DISM` | `dism /Enable-Feature` | `FeatureName` |

`ProductCode`/`UninstallKey` and `InstallPath` are used for idempotency checks.
When `InstallPath` is set, it is authoritative: a stale `UninstallKey` does not
make the application look installed. A path ending in `\*` checks that the
directory exists and is not empty. `UninstallKey` is used only when `InstallPath`
is omitted. `PostInstall` runs after installation; `CopyFiles` copies files with
`{InstallPath}` substitution.

A wildcard in `InstallPath` (for example `C:\Program Files\MyApp*`) is an
**existence marker**, not a version comparison. If it matches one OR several
directories, the application is considered installed and the installer is skipped.
Files are ignored; hidden directories are included. This prevents reinstall loops
when an application keeps several versioned folders side by side.

Do not use a wildcard as the concrete installation target in installer arguments
(for example `/D=[InstallPath]` or `INSTALLDIR=[InstallPath]`). The wildcard is for
detection only; it does not choose a destination folder. If the application is
absent and the installer needs a target, configure a fixed path or let the vendor
installer choose its default. For MSI, `ProductCode` is version-specific; for
upgrade-stable detection prefer the vendor `UninstallKey` or a precise path/marker.

## Appx and MSIX packages

```json
"AppxPackages": {
  "RepositoryRoot": "\\\\fileserver.example.local\\Deploy$\\Appx",
  "RetryCount": 2,
  "RetryDelaySeconds": 5,
  "RollbackDependenciesOnFailure": true,
  "ValidateManifest": true,
  "Packages": [
    {
      "Name": "Calculator",
      "PackagePath": "Calculator\\Microsoft.WindowsCalculator.msixbundle",
      "PackageName": "Microsoft.WindowsCalculator",
      "Version": "1.0.0.0",
      "Dependencies": [
        "Calculator\\Dependencies\\Microsoft.VCLibs.x64.appx",
        { "Path": "Calculator\\Dependencies\\Microsoft.UI.Xaml.appx", "PackageName": "Microsoft.UI.Xaml" }
      ],
      "ForceUpdate": false
    }
  ]
}
```

For each selected package, all dependencies are installed first, then the main
`.appx`/`.msix`/`.msixbundle`. `PackagePath` and `Dependencies` are relative to
`RepositoryRoot`; absolute and UNC paths are also accepted. Dependency paths are
resolved relative to the package directory first, then the repository root.

`PackageName` is used for `Get-AppxPackage`; if it is empty, the installer
reads `Identity` from the package manifest. An already installed package is
skipped when its version is at least `Version` (or `MinimumVersion`); a newer
installed version is never downgraded. Dependencies that are already installed
are skipped too. `0x80073D02` ("resources are in use") is reported without
automatic retries because it needs the blocking application to be closed.
`ForceUpdate` reinstalls unless the installed version is newer. A dependency can
be a string or an object with `Path`, `PackageName` and `MinimumVersion`; the
object form enables rollback of dependencies installed during this run and
enforces `MinimumVersion`. `RetryCount` and `RetryDelaySeconds` control transient
`Add-AppxPackage` failures.

If `ValidateManifest` is true, `.appx`/`.msix` manifests are checked for
`PackageDependency` entries; undeclared and missing dependencies produce warnings.
Bundles are skipped. Menu item 13 opens the Appx submenu; `0` installs all
packages and a number installs one. In TestMode the installation is simulated and
logged.

## Autostart and tweaks

```json
"AutoStartApps": {
  "Microsoft Teams": ["ms-teams", "Teams"]
},
"AutostartTweaks": {
  "MicrosoftTeams": {
    "Enabled": true,
    "TriggerKey": "Microsoft Teams",
    "ScheduledTasks": ["UpdateNotificationToast"],
    "ServiceNamePattern": "",
    "ScheduledTaskPattern": "",
    "PolicyPath": "HKLM:\\SOFTWARE\\Policies\\Microsoft\\Teams",
    "PolicyValues": { "DisableAutoStart": 1 }
  }
}
```

A group key in `AutostartTweaks` is arbitrary; `TriggerKey` must match an
`AutoStartApps` key, otherwise the tweak is skipped. Service patterns, task
patterns, exact task names and registry policy values are supported.

## Desktop and taskbar

```json
"DesktopSettings": {
  "RestartExplorer": true,
  "RegistrySubPath": "Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\HideDesktopIcons\\NewStartPanel",
  "Icons": [
    { "Clsid": "{20D04FE0-3AEA-1069-A2D8-08002B30309D}", "Name": "This PC", "Hidden": false }
  ]
},
"TaskbarSettings": {
  "DisableTaskView": true,
  "DisableWidgets": true,
  "RestartExplorer": true
}
```

## Power and NumLock

```json
"PowerSettings": {
  "DesiredPlan": "381b4222-f694-41f0-9685-ff5bb260df2e",
  "SetActiveAfterChanges": true,
  "Settings": [
    { "Label": "Turn off display", "SubGroupGuid": "238c9fa8-0aad-41ed-83f4-97be242c8f20", "SettingGuid": "29f6c1db-86da-48c5-9fdb-f2b67b1f44da", "Minutes": 45, "Target": "Both" }
  ]
},
"NumLock": {
  "EnabledValue": "2",
  "DisabledValue": "0",
  "ApplyToDefaultUser": true
}
```

`DesiredPlan` accepts a power-plan GUID (recommended, locale-independent) or a
display name for backward compatibility. `Target`: `AC`, `DC` or `Both`.
`NumLock.EnabledValue`: `2` enables NumLock; `DisabledValue`: `0` disables it.

## Folder redirection

```json
"FolderRedirection": {
  "RootFolderName": "Users",
  "PreferredDriveLetter": "D",
  "ExcludedDriveLetters": [],
  "AllowedDriveTypes": [3],
  "MirrorShellFolders": true,
  "Folders": [
    { "Name": "Desktop", "RegValueName": "Desktop" },
    { "Name": "Documents", "RegValueName": "Personal", "KnownFolderGuid": "{F42EE2D3-909F-4907-8871-4C22FC0BF756}" }
  ]
}
```

`Name` is the folder name on the target drive; `RegValueName` is the value in
`User Shell Folders`. `AllowedDriveTypes`: `3` — local fixed disk, `4` — network
drive, `5` — CD/DVD. The system drive is detected automatically (via
`Win32_OperatingSystem.SystemDrive`/`%SystemDrive%`) and always excluded, even
when it is not `C:`. If no suitable drive exists, the step fails.

Windows applies redirection reliably only when `User Shell Folders` holds BOTH the
classic value (`Personal`, `My Pictures`, …) and the Known Folder GUID that the
folder's **Location** tab creates. Set `KnownFolderGuid` for every library folder
(`Desktop` needs none), otherwise the folder changes only in Quick access — not in
"This PC", libraries or apps. With `MirrorShellFolders` (default `true`) the
expanded paths are also written to `Shell Folders` (`ShellFoldersSubPath`) so the
change applies immediately. Known GUIDs: Documents
`{F42EE2D3-909F-4907-8871-4C22FC0BF756}`, Downloads
`{7D83EE9B-2244-4E70-B1F5-5393042AF1E4}`, Pictures
`{0DDD015D-B06C-45D5-8C4C-F59713854639}`, Music
`{A0C69A99-21C8-4671-8703-7934162FCF1D}`, Videos
`{35286A68-3C57-41A1-BBB1-0EAE73D76C95}`.

## Outlook signature

```json
"SignatureSettings": {
  "TemplatePath": "\\\\fileserver.example.local\\Deploy$\\Templates\\signature-template.htm",
  "LogoSource": "\\\\fileserver.example.local\\Deploy$\\Templates\\logo.jpg",
  "FallbackCompany": "Example Company",
  "FallbackEmailDomain": "example.com",
  "OutputRoot": "Desktop",
  "GenerateRtf": true,
  "SetAsDefaultSignature": true
}
```

Placeholders are filled from AD data; fallbacks are used for empty attributes.
`OutputRoot`: `Desktop` or `Temp`.

## Context menu and interactive menu

```json
"ContextMenu": {
  "EnableClassic": true,
  "RestartExplorer": true
},
"Menu": {
  "Title": "Windows 10/11 Configurator",
  "ExitChoice": "0",
  "RunAllLabel": "Run all these steps",
  "ContinuePrompt": "Press Enter to continue",
  "InvalidChoiceMessage": "Invalid choice",
  "InvalidChoiceDelaySeconds": 1,
  "Items": [
    { "Id": "1", "Label": "Activate Windows (KMS)", "Step": "Activation", "Color": "White", "RequiresUser": false },
    { "Id": "3", "Label": "Install applications", "Step": "InstallSubmenu", "Color": "White", "RequiresUser": true, "HasSubmenu": true }
  ]
}
```

`Step` must match a step name from `Get-StepDefinitions` (aliases are normalized),
or be `RunAll`/`InstallSubmenu`.

## Windows versions

```json
"WindowsVersions": [
  { "MinBuild": 26300, "Label": "Win11-26H2" },
  { "MinBuild": 26100, "Label": "Win11-24H2" }
]
```

The list is sorted by build number in descending order; the label is used by the
`{VersionLabel}` token.

## Private configurations

Do not commit production values. `.gitignore` excludes:

- `config/config.local.json`, `config/*.local.json`, `config/prod.json`;
- `secrets/`, `vault/`, `*.bin` (DPAPI blobs).

CI also checks that known corporate identifiers do not appear in code.
