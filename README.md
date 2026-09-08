# Download and Install Microsoft Office (Microsoft 365) on Windows

A step-by-step guide and ready-to-use Office Deployment Tool (ODT) configuration to download and install **Microsoft 365 Apps for enterprise (formerly Office 365 ProPlus)** on Windows. Set up 64-bit Office in English with a custom app selection using `setup.exe /configure installer.xml`.

This repository is for users looking for a Microsoft Office installation guide, an Office 365 setup configuration, or a way to deploy Word, Excel, PowerPoint, and Access with selected apps excluded. Office installation files are downloaded from Microsoft; the repository contains the deployment tool and XML configuration, not the full Office suite.

[Installation guide](#how-to-download-and-install-microsoft-office-on-windows) · [App selection](#what-this-configuration-installs) · [Download files first](#optional-download-office-installation-files-first) · [Troubleshooting](#troubleshooting) · [FAQ](#frequently-asked-questions)

**Administrator privileges are required.** Right-click **Command Prompt** or **PowerShell**, select **Run as administrator**, and approve the Windows User Account Control (UAC) prompt. If your account is not an administrator, you will need administrator credentials or help from your IT administrator.

**Quick start:** In the administrator Command Prompt, navigate to the extracted repository folder and run:

```bat
setup.exe /configure installer.xml
```

> A valid license for the configured Microsoft 365 product is required. This repository provides installation configuration; it does not provide a subscription, product key, or activation bypass.

## What this configuration installs

The settings below come from [`installer.xml`](installer.xml):

| Setting | Value |
| --- | --- |
| Product | Microsoft 365 Apps for enterprise (`O365ProPlusRetail`) |
| Architecture | 64-bit |
| Language | English — United States (`en-us`) |
| Update channel | Current Channel |
| Automatic updates | Enabled |
| Pinned Office version | None |

**Word, Excel, PowerPoint, and Access** are not excluded by this configuration. App availability and actual installation behavior depend on the Office build, your device, and any existing Office installation.

The configuration explicitly excludes these app IDs:

| App ID | Application |
| --- | --- |
| `Groove` | Legacy OneDrive for Business sync client |
| `Lync` | Skype for Business |
| `OneDrive` | OneDrive |
| `OneNote` | OneNote |
| `Outlook` | Classic Outlook |
| `OutlookForWindows` | New Outlook for Windows |
| `Publisher` | Publisher |
| `Teams` | Microsoft Teams |

These are Office deployment settings, not a general cleanup script for independently installed Windows apps.

## Repository files

```text
office365/
├── setup.exe                         # Microsoft Office Deployment Tool
├── installer.xml                     # Custom configuration used by this guide
├── configuration-Office365-x64.xml    # Separate sample configuration
└── README.md
```

**Use `installer.xml` for the custom installation.** The separate `configuration-Office365-x64.xml` sample includes both `O365ProPlusRetail` and `VisioProRetail`, with no app exclusions. It is not interchangeable with the custom configuration; Visio requires its own appropriate license.

## Before you begin

- Use a Windows PC that meets the current [Microsoft 365 system requirements](https://www.microsoft.com/en-us/microsoft-365/microsoft-365-and-office-resources). This configuration requests 64-bit Office.
- Have administrator access and an internet connection for downloading Office and signing in.
- Confirm that your account is licensed for the configured product. This enterprise configuration may not match a Personal, Family, or business subscription.
- Save your work and close Office applications before installation.
- Review existing Office, Visio, and Project installations for architecture or version conflicts. This XML does not include an explicit removal or architecture migration step.

## How to download and install Microsoft Office on Windows

### 1. Download the repository

On GitHub, choose **Code → Download ZIP**, then extract the ZIP into a folder of your choice. Run the installer from the extracted folder, not from inside the ZIP archive.

Confirm that `setup.exe` and `installer.xml` are in the same folder. If needed, obtain an updated Office Deployment Tool from the [Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=49117) and extract it. Keep your custom `installer.xml` alongside the extracted `setup.exe`.

### 2. Open an administrator terminal

Open the Start menu, search for **Command Prompt** or **PowerShell**, and choose **Run as administrator**.

### 3. Run setup

Replace the example path below with the folder where you extracted the repository. GitHub ZIP downloads may have a branch suffix such as `office365-main`.

**Command Prompt:**

```bat
cd /d "C:\Users\muneeb\Downloads\office365"
setup.exe /configure installer.xml
```

`cd /d` changes both the drive and directory if necessary.

**PowerShell:**

```powershell
Set-Location "C:\Users\muneeb\Downloads\office365"
.\setup.exe /configure .\installer.xml
```

PowerShell requires the ` .\ ` prefix when running an executable from the current directory.

### 4. Finish installation and activate

Follow any setup prompts and allow the installation to complete. Keep your connection available while Office downloads.

Open Word or Excel from the Start menu, then sign in with your licensed account if prompted. Check **File → Account** to review activation and product information.

## Optional: download Office installation files first

From an administrator Command Prompt in the repository folder:

```bat
setup.exe /download installer.xml
setup.exe /configure installer.xml
```

The first command downloads the Office installation files; the second installs Office. In PowerShell, use ` .\setup.exe ` instead of `setup.exe`.

For the default local download workflow, keep the generated `Office` folder alongside the setup files when copying them to another machine. Downloading files first does not eliminate licensing or activation requirements. See Microsoft's [ODT overview](https://learn.microsoft.com/en-us/microsoft-365-apps/deploy/overview-office-deployment-tool) for deployment details.

## Customize the app selection

Make a backup of `installer.xml`, then open it in a text editor.

- **Include an excluded app:** Remove its corresponding `<ExcludeApp ... />` line. For example, remove `<ExcludeApp ID="OneNote" />` to stop excluding OneNote.
- **Exclude Access:** Add `<ExcludeApp ID="Access" />` inside the existing `<Product>` element.
- **Change the language:** Replace `en-us` with a supported language ID.
- **Change the product, architecture, or channel:** Check compatibility and licensing before editing `Product ID`, `OfficeClientEdition`, or `Channel`.

Save the XML and run the configure command again to apply your configuration. On an existing Office installation, exclusions can change installed apps; review the configuration before rerunning it. Consult Microsoft's [configuration reference](https://learn.microsoft.com/en-us/microsoft-365-apps/deploy/office-deployment-tool-configuration-options) for supported values and existing-installation behavior.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `setup.exe` is not recognized | Navigate to the extracted folder and confirm the file exists. In PowerShell, use `.\setup.exe`. |
| Setup cannot find the XML file | Confirm the file is named `installer.xml`, not `installer.xml.txt`, and that you are in the correct folder. |
| Permission or elevation error | Reopen the terminal with **Run as administrator**. |
| Download fails | Check connectivity, available storage, and whether a proxy or organizational policy blocks Office downloads. |
| Architecture or existing Office conflict | Review the installed Office, Visio, and Project editions before changing or removing anything. |
| An unexpected app appears | Verify that you used `installer.xml`, not the sample XML. Also check whether the app was already installed separately. |
| Activation fails | Confirm the signed-in account has a license matching the configured product; contact your Microsoft 365 administrator if applicable. |

If setup still fails, record the exact error message and inspect the setup logs in `%TEMP%`. Include the error and relevant configuration details when requesting help, but remove account information and other private data from shared logs.

## Frequently asked questions

### How do I download Microsoft Office using this repository?

Download and extract the repository, open Command Prompt as administrator in that folder, and run `setup.exe /configure installer.xml`. Follow the [installation guide](#how-to-download-and-install-microsoft-office-on-windows) for the complete commands and prerequisites. Use `setup.exe /download installer.xml` if you want to download installation files before installing.

### Is this a free Microsoft Office download or license?

The configuration does not include an Office license. You need a valid license for the configured Microsoft 365 product to activate and use the installed apps. Downloading the deployment tool or installation files does not grant a subscription.

### Is this Office 365 or Microsoft 365?

The configuration targets Microsoft 365 Apps for enterprise, formerly called Office 365 ProPlus. Its deployment product ID is `O365ProPlusRetail`. It does not target a perpetual Office 2021 or Office 2024 edition.

### Can I install only Word, Excel, and PowerPoint?

The supplied configuration also leaves Access enabled. To exclude Access, add `<ExcludeApp ID="Access" />` inside the existing `<Product>` element in `installer.xml` before running setup. See [Customize the app selection](#customize-the-app-selection).

### Do I need administrator privileges?

Yes. Open Command Prompt or PowerShell with **Run as administrator** before running setup. A standard Windows account may need administrator credentials or assistance from an IT administrator.

## Notes for GitHub users

- The downloaded Office payload is not part of the configuration. Keep generated `Office/` downloads and temporary logs out of commits.
- Obtain tool updates from Microsoft; a bundled `setup.exe` can become outdated.
- This is an independent convenience repository and is not affiliated with Microsoft. Microsoft software remains subject to its applicable license terms.
