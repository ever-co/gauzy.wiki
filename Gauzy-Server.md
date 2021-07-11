# Ever Gauzy Server

-   Download Gauzy Server for your OS from <https://github.com/ever-co/gauzy/releases>
-   Setup Gauzy Server and run it
-   You can select all defaults, i.e. "SQLite" DB, and "Default" port (that set port 5620 value for API). Click "Save," and after a couple of seconds (minutes), it will create a local SQLite DB
-   Note: it is recommended to use PostgreSQL instead of SQLite for production setup
-   Gauzy Server is ready to use
-   You can install Gauzy Desktop App or connect to Gauzy Server from your browser. 
-   Login with `admin@ever.co` and password `admin` to check Admin functionality. Note: an Admin user is not an employee, so you can't track time with this user.
-   You can login with `employee@ever.co` and password `123456` to check Desktop Timer and other functionality from the "Employee" perspective (such user is an Employee).

## Building Manually

If you want to build a Server manually, you need to run one of the following commands from the root of mono-repo:

- `yarn build:gauzy-server:windows` for Windows
- `yarn build:gauzy-server:mac` for Mac
- `yarn build:gauzy-server:linux` for Linux

After the build is finished, you can find binary packages in the `dist/apps/gauzy-server` folder.

## Troubleshooting

### Windows

Check logs in `C:\Users\YOUR_USER_NAME\AppData\Roaming\gauzy-server\logs\main.log` file.

## Legal Notice

The links to third-party software are being provided as a convenience and for informational purposes only; they do not constitute an endorsement or approval of any of the products, services, or opinions of the corporation or organization, or individual. Ever Co. LTD bears no responsibility for the accuracy, legality, or content of the external sites or applications or for subsequent links. Contact the external site or application vendor for answers to questions regarding its content.
