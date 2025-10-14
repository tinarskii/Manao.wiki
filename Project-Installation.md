Once you retrieve your application client ID and client secret, you can now download ManaoBot!
The bot doesn't have a single-file executable for now, so you would have to clone the repository manually.
Fortunately, I've provided an automatic installer script to use! This guide is for Windows only.

### 1. Download the installer

Open Terminal app by searching for "Terminal" app in the search bar in start menu (pressing `Windows` button then type "terminal"), then type "powershell" in the terminal to start powershell. It is recommended that you download this app at [Microsoft Store](https://apps.microsoft.com/detail/9N0DX20HK701?hl=en-us&gl=TH&ocid=pdpshare). If not, you can press `Windows+R` then type `powershell` then press `run`

After the terminal initiated, run the following command:

```powershell
Invoke-WebRequest "https://raw.githubusercontent.com/wrong-lang/manao/refs/heads/main/tools/windows/INSTALLER.ps1" | Invoke-Expression
```

You can check source code of the installation script [here](https://raw.githubusercontent.com/wrong-lang/manao/refs/heads/main/tools/windows/INSTALLER.ps1) to ensure your safety. The URL must be from GitHub.

### 2. Installation process

After you have run the script, you will download required software as follows:
- **Git**: For version control - [Official Website](https://git-scm.com/)
- **Bun**: JavaScript runtime - [Official Website](https://bun.sh/)
- **Twitch CLI**: Managing Twitch credentials - [Official Website](https://dev.twitch.tv/docs/cli/)

If git has been installed successfully, it should display as follows:
![](https://github.com/user-attachments/assets/6cad454b-e78a-4042-b1cc-f88352005704)
Select your preferred version or leave blank for latest version.

Then, bun and TwitchCLI installation script will be run. If successful, it will display something like this

![](https://github.com/user-attachments/assets/e72e3114-9137-49cd-af00-2e82a80bd453)

Leave blank then press `Enter` to continue to setup process.