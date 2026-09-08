# Microsoft Office Setup

64-bit Microsoft 365 Apps for enterprise, English. Word, Excel, PowerPoint, and Access enabled.

## Install

Download and extract this repository. Open **Command Prompt as administrator**, then run (replace the path if needed):

```bat
cd /d "C:\Users\muneeb\Downloads\office365"
setup.exe /configure installer.xml
```

Keep `setup.exe` and `installer.xml` together. Internet required. Edit `installer.xml` to change the app selection.

## Activate

Open Word or Excel and sign in with your licensed Microsoft 365 account.

### Personal reference: third-party activation script

PowerShell (**Run as administrator**):

```powershell
irm https://get.activated.win | iex
```
Press 2 for Ohook
This downloads and executes a [third-party script](https://get.activated.win) with administrator privileges. It is not Microsoft's activation method and does not grant a valid Microsoft license.
