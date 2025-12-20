## Downloads

Please see the list of Gauzy Apps and Download (Releases) links.

#### Server

[Server Releases](https://github.com/ever-co/ever-gauzy-server/releases)  

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/gauzy-server)

#### API Server

[API Server Releases](https://github.com/ever-co/ever-gauzy-api-server/releases)  

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/gauzy-api-server)

#### Desktop App

[Desktop App Releases](https://github.com/ever-co/ever-gauzy-desktop/releases)  

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/gauzy-desktop)

#### Desktop Timer App

[Desktop Timer App Releases](https://github.com/ever-co/ever-gauzy-desktop-timer/releases)  

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/gauzy-desktop-timer)

#### Desktop Agent
[Desktop Agent Releases](https://github.com/ever-co/ever-gauzy-agent/releases)  

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/gauzy-agent)

#### Desktop MCP Server
[Desktop MCP Server Releases](https://github.com/ever-co/ever-gauzy-mcp-server/releases)  

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/gauzy-mcp-server)

## Desktop App Setup

-   Download the Ever Gauzy Desktop App for your OS from <https://github.com/ever-co/ever-gauzy-desktop/releases> or from official downloads page <https://gauzy.co/downloads>.
-   Setup Gauzy Desktop App and run it.
-   You can select all defaults, i.e., "Integrated" mode, "SQLite" DB, and "Default" port (that set port 5620 value for API). Click "Save," and after a couple of seconds (minutes), it will create a local SQLite DB
-   Gauzy Desktop App is ready to use
-   You can login with `admin@ever.co` and password `admin` to check Admin functionality. Note: an Admin user is not an employee, so you can't track time with this user.
-   You can login with `employee@ever.co` and password `123456` to check Desktop Timer and other functionality from the "Employee" perspective (such user is an Employee).

### ActivityWatch integration

Desktop App can connect to [ActivityWatch](https://activitywatch.net)[*](https://github.com/ever-co/gauzy/blob/develop/README.md#legal-notice) API to collect more statistics related to running apps and visit Urls. If you need that functionality, you can install [ActivityWatch](https://activitywatch.net)[*](https://github.com/ever-co/gauzy/blob/develop/README.md#legal-notice) and make sure it's running, and you selected the "ActivityWatch" checkbox in Gauzy Desktop App. 

Note: you can also install ActivityWatch Browser Extensions (see bottom of https://activitywatch.net/downloads page). It will allow ActivityWatch to collect open tabs statistics from Firefox / Chrome browsers and Gauzy Platform will sync that data from ActivityWatch into Gauzy DB.

Below is information about Gauzy build-in capabilities and ActivityWatch integration capabilities:

| Features        |        ActivityWatch        | Gauzy Built-in |
|----------|:-------------:|:------:|
| Window Title    |        Yes        |  Yes |
| App name        |        Yes        |  Yes |
| Browser Opened Url     |        Yes        |  No  |
| User Activity % |        No         |  Yes |

## Setup Wizard Steps

![Screen1](https://docs.gauzy.co/desktop/setup/screen1.png)

![Screen2](https://docs.gauzy.co/desktop/setup/screen2.png)

![Screen3](https://docs.gauzy.co/desktop/setup/screen3.png)

![Screen4](https://docs.gauzy.co/desktop/setup/screen4.png)

![Screen5](https://docs.gauzy.co/desktop/setup/screen5.png)

## Building Manually

If you want to build a Desktop App manually, you need to run one of the following commands from the root of mono-repo:

- `yarn build:desktop:windows` for Windows
- `yarn build:desktop:mac` for Mac
- `yarn build:desktop:linux` for Linux

After the build is finished, you can find binary packages in the `dist/apps/desktop-packages` folder.

## Debugging

See [Debugging Gauzy Desktop Apps](https://github.com/ever-co/ever-gauzy/wiki/Debugging-Gauzy-Desktop-Apps).

## Troubleshooting

### Common

- If you can't run Timer (e.g., it's greyed in the menus), it might be because the user you are using is not an Employee Role

### Mac OS

1.  **If you get this Error when installing  :** `the app is damaged and you should move it to the trash folder` Run this command in you terminal : 
> `xattr -cr /Applications/Gauzy\ Desktop\ Timer.app`



2. **If you install [ActivityWatch](https://activitywatch.net)[*](https://github.com/ever-co/gauzy/blob/develop/README.md#legal-notice) on MacOS Monterey**, please see https://github.com/ActivityWatch/activitywatch/issues/334#issuecomment-1052392579

3. **If after installation, the timer does not make a screenshot,**

> - Jump to preferences --> Security & privacy,
> - If it's already checked, uncheck then check, it will solve you're issue

> - Monterey version

<img width="1171" alt="Screen Shot 2022-08-23 at 11 14 00 AM" src="https://user-images.githubusercontent.com/45813955/203311774-996f67fc-8624-49f4-a481-3a0505c50427.png">

> - Somona version

<img width="743" alt="Screenshot 2024-07-20 at 20 51 33" src="https://github.com/user-attachments/assets/88485a39-8eae-4b79-ae15-bb4d526f3c8a">
<img width="743" alt="Screenshot 2024-07-20 at 20 51 43" src="https://github.com/user-attachments/assets/22365c32-bb74-423b-9f59-12e9e62ca702">



- if after installation, you keep seeing an "Accessibility Access" popup

![image](https://github.com/ever-co/ever-gauzy/assets/118497/f7da61d0-e550-437b-bd38-db29417b1591)
![image](https://github.com/ever-co/ever-gauzy/assets/118497/7377a4cf-6971-4a09-aac6-5ccb9ee72342)

- Completely close Gauzy Desktop Timer,
- Remove Gauzy Desktop Timer from accessibility by clicking (-) then.
- Add Gauzy Desktop Timer again to accessibility by clicking (+).
- Launch Gauzy Desktop Timer and start.
- if this window keeps popping up even you gave it the permission, execute this command in terminal `tccutil reset Accessibility` and then enable accessibility manually in `System Settings → Privacy & Security → Accessibility`


### Ubuntu / Linux

See [Troubleshoot Desktop Apps on Linux](https://github.com/ever-co/ever-gauzy/wiki/Troubleshoot-Desktop-Apps-on-Linux).

### Windows

See [Troubleshoot Desktop Apps on Windows](https://github.com/ever-co/ever-gauzy/wiki/Troubleshoot-Desktop-Apps-on-Windows).

## How to build & run multiple Gauzy Desktop Timer instances

To be able to run multiple Desktop App instances on your PC/Mac, please see [How to build & run multiple Gauzy Desktop Timer instances](https://github.com/ever-co/ever-gauzy/wiki/How-to-build-&-run-multiple-Gauzy-Desktop-Timer-instances).

## How to get Logs

By default, Desktop apps writes logs to the following locations:

- on Linux: ~/.config/{app name}/logs/main.log
- on macOS: ~/Library/Logs/{app name}/main.log
- on Windows: %USERPROFILE%\AppData\Roaming\{app name}\logs\main.log

## Legal Notice

The links to third-party software are being provided as a convenience and for informational purposes only; they do not constitute an endorsement or approval of any of the products, services, or opinions of the corporation or organization, or individual. Ever Co. LTD bears no responsibility for the accuracy, legality, or content of the external sites or applications or for subsequent links. Contact the external site or application vendor for answers to questions regarding its content.

Please see the list of third-party software below:

- [ActivityWatch](https://activitywatch.net)
