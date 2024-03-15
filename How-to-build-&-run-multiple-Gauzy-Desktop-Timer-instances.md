# How to build & run multiple Gauzy Desktop Timer instances

### To run multiple Gauzy Desktop Timer instances, you have to change these vars in the env files:
- `DESKTOP_TIMER_APP_NAME='gauzy-desktop-timer'`

- `DESKTOP_TIMER_APP_DESCRIPTION='Gauzy Desktop Timer`

- `DESKTOP_TIMER_APP_ID='com.ever.gauzydesktoptimer'`

### Now you can run one of these commands based on your OS to build a different instance: 
- _Windows:_ `yarn run build:desktop-timer:windows`
- _Linux:_ `yarn run build:desktop-timer:linux`
- _Mac:_ `yarn run build:desktop-timer:mac`