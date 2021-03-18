## How to debug Gauzy Desktop Apps using VS Code?
### How to debug **DESKTOP-TIMER** app without build to execute file.

```
— After change **Electron** files are below
 	— apps/desktop-timer/src/index.ts
 	— libs/desktop-libs/*
 	— libs/desktop-window/*

    How to run script after change **Electron** files
 	— yarn prepare:desktop-timer
 	— npx electron ./dist/apps/desktop-timer/apps/desktop-timer/src/

— After change **Angular** files are below
 	— apps/desktop-timer/* (except index.ts)
 	— libs/desktop-ui-lib/*

 	How to run script after change **Angular** files
 	— yarn ng build desktop-timer --prod --base-href ./
 	— npx electron ./dist/apps/desktop-timer/apps/desktop-timer/src/

— After change **Angular** and **Electron** files
 	— yarn build:desktop-timer
 	— npx electron ./dist/apps/desktop-timer/apps/desktop-timer/src/

```

### How to debug **DESKTOP APP** app without build to execute file.

```
— After change **Electron** files are below
 	— apps/desktop/src/index.ts
	— libs/desktop-libs/*
	— libs/desktop-window/*

    How to run script after change **Electron** files
 	— yarn prepare:desktop
	— npx electron ./dist/apps/desktop/apps/desktop/src/

— After change **Angular** files are below
 	— apps/dekstop/* (except index.ts)
	— libs/desktop-ui-lib/*

 	How to run script after change **Angular** files
 	— yarn ng build desktop --prod --base-href ./
	— npx electron ./dist/apps/desktop/apps/desktop/src/

— After change **Gauzy Api/Web** 
	— yarn build:desktop
	— npx electron ./dist/apps/desktop/apps/desktop/src/

```
