## Authentication vs Authorization
From [this answer](https://stackoverflow.com/questions/6556522/authentication-versus-authorization) on StackOverflow:

**Authentication** is the process of ascertaining that somebody really is who they claim to be.

**Authorization** refers to rules that determine who is allowed to do what. E.g. Adam may be authorized to create and delete databases, while Usama is only authorized to read.

## Authentication in Gauzy
Authentication in Gauzy is done by issuing [JWT tokens](https://jwt.io/).

### Authentication in the front-end
1. For restricting certain modules which only need to be available to logged-in users, we can use the AuthGuard i.e. `./@core/auth/auth.guard`
2. All modules which fall under the `/pages` route already have the `AuthGuard`. This is done in `app-routing.module.ts`
```
{
 path: 'pages',
 loadChildren: () =>
 import('./pages/pages.module').then((m) => m.PagesModule),
 canActivate: [AuthGuard, AppModuleGuard]
}
```

### Authentication in the back-end
1. In the backend, authentication is achieved through [Nestjs Passport Strategy](https://docs.nestjs.com/techniques/authentication#authentication).
2. Any controller or route can be made "private" so that only logged-in users have access to it using AuthGuard from @nestjs/passport. This can be used before any controller or route. If used on a controller, all routes will become private.
 
Using AuthGuard for a controller:
```
@UseGuards(AuthGuard('jwt'))
@Controller()
export class CandidateController extends CrudController<Candidate>
```

Using AuthGuard for a single route:
```
@UseGuards(AuthGuard('jwt'))
@Post('/emails')
async createManyWithEmailsId(
```

## Authorization in Gauzy
1. Gauzy uses a basic custom implementation of [Role-based access control (RBAC)](https://en.wikipedia.org/wiki/Role-based_access_control) for Authorization. 
2. In short, every user has a _'role'_ and each role has _'permissions'_.
3. For any UI page, component, or backend API we can check permissions and conditionally enable/disable the pages/end-points.

### Authorization in the front-end
1. When a user logs in, the permissions are loaded & kept in the store. So to access the available permissions for a user we do not need to make an API call again. If the permissions change, the change is reflected in the next hard refresh of the page.
2. There is a utility function `hasPermission` which can be used directly to check for permission.

The utility function can be used like:
```
this.store.hasPermission(PermissionsEnum.PUBLIC_PAGE_EDIT);
```

It is recommended to subscribe to userRolePermissions in the store and use it like this:
```
this.store.userRolePermissions$
 .pipe(takeUntil(this._ngDestroy$))
 .subscribe(() => {
   this.hasPermissionE = this.store.hasPermission(PermissionsEnum.ORG_EXPENSES_VIEW);
  });
```

### Authorization in the back-end
1. We can easily restrict APIs to only respond to users who have a certain permission using the `PermissionGuard` i.e. `api/src/app/shared/guards/auth/permission.guard.ts`
2. If any controller or route has the PermissionGuard, the API will only be available when a user with that specific permission is logged in.
3. It can be used like:
```
@UseGuards(PermissionGuard)
@Permissions(PermissionsEnum.ORG_CANDIDATES_INTERVIEWERS_EDIT)
@Delete('deleteBulkByInterviewId')
async deleteBulkByInterviewId( ...
```

#### Important note about using roles directly for Authorization!
Though there are RoleGuards available in both front-end & back-end it is highly recommended NOT to use them unless totally required. 
Also, any condition like `role === RolesEnum.ADMIN` etc. should be thought through, double-checked and avoided at all costs, unless absolutely necessary, any such condition should go through a stringent review.


***

# Steps to configure "Google Application"

### Create the **Google Application**
1. To use google OAuth, we have to create application on your google console.
2. Go to [console devloper](https://console.developers.google.com/) and create an application from screen.
![](https://raw.githubusercontent.com/ever-co/ever-gauzy-docs/master/docs/assets/social-login/01-auth.png)
3. Click on "NEW PROJECT" and fill required details and then click the "Create" button.

### Setup "OAuth consent screen"
1. Click “OAuth consent screen” menu at the sidebar from screen.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/02-auth.png?raw=true)
2. Select "External" option so the application can be used by any google account and then click CREATE.
3. On the consent screen, make sure you only fill the "App Name" and "User support email" and "Developer contact information" nothing else because this is just for testing purposes. Click "SAVE AND CONTINUE" button from screen.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/03-auth.png?raw=true)

### Get App credentials

To get app credentials click on “Credentials” menu at the sidebar.

1. Click "CREATE CREDENTIALS" button on top header and select "OAuth Client ID" from screen.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/04-auth.png?raw=true)
2. Select "Web applications" option from next "Create OAuth client ID" screen then fill the "Authorized JavaScript origins" and "Authorized redirect URIs" URI.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/05-auth.png?raw=true)
3. The "Authorized JavaScript origins" refers to where our request will be coming. 
```
i.e. Authorized redirect URIs - http://localhost:3000
```
4. The "Authorized redirect URIs" refers to the particular endpoint in our app where google will return the response after authenticate a user.
```
i.e. Authorized redirect URIs - http://localhost:3000/api/auth/google/callback
```
5. Click "CREATE" button. You should get your app credentials from the screen.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/06-auth.png?raw=true)
6. Copy the credentials and save into the `.env` file like below or you can check into the `.env.sample` file.
```
GOOGLE_CLIENT_ID=XXXXXXX
GOOGLE_CLIENT_SECRET=XXXXXXX
GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback
```

***

# Steps to configure "Facebook Application"

### Create the **Facebook Application**

1. Login to your Facebook account and navigate to [https://developers.facebook.com](https://developers.facebook.com)

2. If you not registered for Facebook developer account, then you need to register Facebook developer from [https://developers.facebook.com](https://developers.facebook.com).

3. If you were already registered for Facebook developer account, then Click on "My Apps" >> "Create App".
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/07-auth.png?raw=true)

### Setup Create App Screen

1. Make sure you fill all the required details from screen.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/08-auth.png?raw=true)

2. From the "PRODUCTS" list page click on “Set Up” button from product with name “Facebook Login”.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/09-auth.png?raw=true)

3. In the left side menu, click on the “Facebook Login” link to expand the sub menu. Click on “Settings” from the sub menu.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/10-auth.png?raw=true)

4. Please enter "Valid OAuth Redirect URIs" and "Redirect URI to Check".

5. How to get to more settings:

a) Click "Use cases" in the sidebar menu and next click button "Customize" next to "Authentication and account creation"

![image](https://github.com/ever-co/ever-gauzy/assets/118497/7e9a0b97-081c-4322-a094-9202321e9385)

b) On the next page click the "Go to Settings" button

![image](https://github.com/ever-co/ever-gauzy/assets/118497/06a782e7-21c0-4611-8c3c-f0101822d5d6)

so you will see a page like below:

![image](https://github.com/ever-co/ever-gauzy/assets/118497/5167d85b-0fe2-471a-955d-cf97d4ff4356)


```
i.e. Valid OAuth Redirect URIs - http://localhost:3000
```
```
i.e. Redirect URI to Check - http://localhost:3000/api/auth/facebook/callback
```

### Get App credentials

1. Now expand the "App settings" menu and select Basic. Here you can find the App ID and  App Secret.
![](https://github.com/ever-co/ever-gauzy-docs/blob/master/docs/assets/social-login/11-auth.png?raw=true)

2. There is also a "Client token" in the "Security" block in the "App settings" -> "Advanced" menu

2. Copy the credentials and save into the `.env` file like below or you can check into the `.env.sample` file.
```
FACEBOOK_CLIENT_ID=XXXXXXX
FACEBOOK_CLIENT_SECRET=XXXXXXX
FACEBOOK_CALLBACK_URL=http://localhost:3000/api/auth/facebook/callback
```

***

# Steps to configure "GitHub Application"

### Create the [GitHub OAuth Application](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app)
> Note: You can create and register an OAuth app under your personal account or under any organization you have administrative access to. A user or organization can own up to 100 OAuth apps.

1. In the upper-right corner of any page, click your profile photo, then click Settings.

> ![image](https://github.com/ever-co/ever-gauzy/assets/41804588/ab885f09-eb90-4014-97a7-1cf16df5ac9d)

2. In the left sidebar, click [Developer settings](https://github.com/settings/developers).

 > ![image](https://github.com/ever-co/ever-gauzy/assets/41804588/6589dfe6-ed29-49ef-9bfc-e75bbf4884b9)

3. In the left sidebar, click OAuth apps.

> ![image](https://github.com/ever-co/ever-gauzy/assets/41804588/8538830c-dd21-433f-bdc7-d44cc4fbbdc8)

4. Click New OAuth App.

> Note: If you haven't created an app before, this button will say, Register a new application.

5. Register a New OAuth Application.

> ![image](https://github.com/ever-co/ever-gauzy/assets/41804588/c2527918-ca55-4f4d-912e-b4ce79f8c96a)
 
**Warning:** Only use information in your OAuth app that you consider public. Avoid using sensitive data, such as internal URLs, when creating an OAuth app.

6. In "Authorization callback URL", type the callback URL of your app.

> ![image](https://github.com/ever-co/ever-gauzy/assets/41804588/48be9896-eda2-421b-8514-145ec6e180aa)

**Note**: OAuth apps cannot have multiple callback URLs, unlike GitHub Apps.

7. Get App Credentials (Copy the "Client ID" and "Client Secret" from the registered OAuth application).
8. Save the credentials in the .env file.

```
GAUZY_GITHUB_OAUTH_CLIENT_ID=XXXXXXX
GAUZY_GITHUB_OAUTH_CLIENT_SECRET=XXXXXXX
GAUZY_GITHUB_OAUTH_CALLBACK_URL=http://localhost:3000/api/auth/github/callback
```

***

# Steps to configure [Twiiter Application](https://developer.twitter.com/en/docs/authentication/overview)

### Step 1: Create a Twitter Developer Account

> 1. Go to the Twitter Developer platform at https://developer.twitter.com/.
> 2. Sign in with your Twitter account or create a new account if you don't have one.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/e3fd2b70-2d58-4ea6-800d-50a673a0c86b)

### Step 2: Create a Twitter App

> 1. Navigate to the Twitter Developer Console.
> 2. Click on the "Projects & Apps" tab.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/0d8026d1-7348-40e8-93ed-3ae98f811c6f)

> 3. Click the "Create App" button.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/45af8fd6-4beb-4185-ab9d-6be6a0a65c4e)

> 4. Fill in the required information (name, description, developer agreement) and click "Create."

### Step 3: Generate API Keys and Access Tokens.

> 1. In your app, go to the "Keys and Tokens" tab.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/931a9981-67b9-4a2e-a65b-e962d5ac31cc)

> 2. Copy the API key and secret under the "Consumer API keys" section.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/27dde3c4-9fee-4bd0-82de-c6eecefe6db6)

### Step 4: Configure App Settings

> 1. Go to the "Settings" tab for your app.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/f73509b2-71ad-45e3-8914-0a0e3e40a8e0)

> 2. Under "App permissions," choose the appropriate level of access.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/100d7bc1-da3e-4eb7-89c9-31d4c9d6a934)

> 3. Save your changes.

### Step 5: Enable 3-legged OAuth

> 1. In the "Settings" tab, go to the "Authentication settings" section.
> 2. Enable the "3-legged OAuth" option.

### Step 6: Callback URL

> 1. Under "App details," specify your callback URL (e.g., http://localhost:3000/api/auth/twitter/callback).

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/3fe19567-b941-4167-a36b-5501c85655bb)

### Step 7: Update .env File

> 1. Create a .env file in the root of your project.
> 2. Add the following lines to the .env file:

```
# Twitter OAuth Configuration
TWITTER_CLIENT_ID=YOUR_API_KEY
TWITTER_CLIENT_SECRET=YOUR_API_SECRET_KEY
TWITTER_CALLBACK_URL=http://localhost:3000/api/auth/twitter/callback
```

***

# Steps to configure [LinkedIn OAuth Application](https://learn.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow)

### Step 1: Create a LinkedIn Developer Account

> 1. Go to the LinkedIn Developer platform at https://www.linkedin.com/developers/.
> 2. Sign in with your LinkedIn account or create a new account if you don't have one.

### Step 2: Create a New App

> 1. Once logged in, click on the "My Apps" tab.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/ae21ed00-9db9-4a5e-ba87-475f60698bda)

> 2. Click the "Create App" button.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/6181224a-b343-403e-8ab2-2f848c66f234)

> 3. Fill in the required information for your app (app name, description, and company).
> 4. Accept the LinkedIn Developer Program Agreement and click "Create App."

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/1684f931-3d32-4931-9797-3ed9a85f3fd1)

### Step 3: Obtain OAuth Credentials

> 1. In the app dashboard, go to the "Auth" section.
> 2. Under "Authentication Keys," note the Client ID and Client Secret. These are your OAuth credentials.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/dc929d9f-7db7-4410-bb7d-bc5f1f82dbc8)

### Step 4: Add Redirect URLs

> 1. Under the "Auth" section, find the "Redirect URLs" field.
> 2. Add the callback URL where LinkedIn will redirect users after they grant access. Example: http://localhost:3000/api/auth/linkedin/callback.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/e06c76f4-6236-4366-bee1-ce3ec8bac412)

### Step 5: Set Permissions

> 1. Under the "Auth" section, find the "OAuth 2.0 scopes" field.
> 2. Choose the necessary permissions your app requires, such as "r_liteprofile" for basic profile information.

### Step 6: Save Changes

> 1. Scroll to the bottom of the page and click the "Update" button to save your changes.

### Step 7: Create/Edit a .env File

> 1. In the root directory of your project, create a file named .env.
> 2. Add the following lines to the .env file:

```
# LinkedIn OAuth Configuration
LINKEDIN_CLIENT_ID=YOUR_CLIENT_ID
LINKEDIN_CLIENT_SECRET=YOUR_CLIENT_SECRET
LINKEDIN_CALLBACK_URL=http://localhost:3000/api/auth/linkedin/callback
```

***

# Steps to configure [Microsoft Application](https://learn.microsoft.com/en-us/azure/active-directory-b2c/identity-provider-microsoft-account?pivots=b2c-user-flow#create-a-microsoft-account-application)

### Step 1: Register a Microsoft Application (Create a Microsoft Online app for social login)

> 1. Go to the Azure portal at (https://portal.azure.com).
> 2. Sign in with your Microsoft account or create a new account if needed.
> 3. From the portal home page, click the navigation menu, click All Services:
> 4. On the All services page, in the navigation pane, click Identity, and then, in the primary pane, click App registrations:

![microsoft-menu](https://github.com/ever-co/ever-gauzy/assets/41804588/7142c6e6-08a9-4b9c-8d91-8b94ae10709b)

### Step 2: Create a New App Registration

> 1. In the Azure portal, navigate to "Azure Active Directory" > "App registrations."

![microsoft-app-registrations](https://github.com/ever-co/ever-gauzy/assets/41804588/2ea466d0-d5fd-4935-8725-5db9afdbea1a)

> 2. On the App registrations page, click New Registration:

![microsoft-new-registration](https://github.com/ever-co/ever-gauzy/assets/41804588/19e04103-ec05-42db-9a8a-53ae7c3822cc)

> 3. Fill in the required information, including the application name and supported account types.

![microsoft-app-name](https://github.com/ever-co/ever-gauzy/assets/41804588/9a2e1cca-7503-4143-9267-5def4212b30b)

> 4. In the Supported account types section, select Accounts in any organizational directory (Any Azure AD directory – Multi-Tenant and personal Microsoft accounts (e.g., Skype, Xbox):

![microsoft-account-type](https://github.com/ever-co/ever-gauzy/assets/41804588/c343d5d8-48d7-4a06-87f0-9a78ff167923)

> 5. Set the redirect URI(s) where Microsoft will redirect users after they grant access. Typically, it's in the format http://localhost:3000/api/auth/microsoft/callback.

![microsoft-add-redirect](https://github.com/ever-co/ever-gauzy/assets/41804588/16cd8ab1-b248-4521-a3af-4eefd6d3f36b)

### Step 3: Obtain Application (Client) ID and Client Secret

> 1. After your application has been created, copy the Application (client) ID: You'll need both the client ID and the client secret in order to configure Microsoft Online as a social login provider.

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/d6ce9536-dcd3-4f5c-ab4b-b560fcfebc1a)

> 2. In the app registration, go to "Certificates & secrets."

![microsoft-manage-menu](https://github.com/ever-co/ever-gauzy/assets/41804588/59fe6e4b-f1c6-449d-a41a-ee5ccd1c571c)

> 3. Under "Client secrets," click on "New client secret."

![microsoft-new-client-secret](https://github.com/ever-co/ever-gauzy/assets/41804588/8a0de007-b245-486c-853d-a7d18bff2a50)

> 4. Provide a description, choose an expiration, and click "Add."

![microsoft-add-secret-dialog](https://github.com/ever-co/ever-gauzy/assets/41804588/8ce21f68-f63f-4629-a48c-5abbadeb097e)

> 5. Note the generated client secret value immediately as it will not be visible again.

### Step 4: Configure Authentication

> 1. In the app registration, go to "Authentication."
> 2. Configure the platform (Web or Mobile) and set the redirect URIs.
> 3. Save your changes.

### Step 5: Set API Permissions

> 1. In the app registration, go to "API permissions."

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/18db97f8-41b6-4ea3-bb51-55f66d18311d)

> 2. Click on "Add a permission" and choose the appropriate APIs (e.g., Microsoft Graph).

![image](https://github.com/ever-co/ever-gauzy/assets/41804588/fb5727d9-ccd7-4bd6-af61-50beeefc2ed3)

> 3. Configure delegated or application permissions as needed.
> 4. Grant admin consent if required.

### Step 6: Create/Edit a .env File

> 1. In the root directory of your project, create a file named .env.
> 2. Add the following lines to the .env file:

```
# Microsoft OAuth Configuration
MICROSOFT_GRAPH_API_URL=https://graph.microsoft.com/v1.0/me
MICROSOFT_AUTHORIZATION_URL=https://login.microsoftonline.com/common/oauth2/v2.0/authorize
MICROSOFT_TOKEN_URL=https://login.microsoftonline.com/common/oauth2/v2.0/token
MICROSOFT_CLIENT_ID=YOUR_CLIENT_ID
MICROSOFT_CLIENT_SECRET=YOUR_CLIENT_SECRET
MICROSOFT_CALLBACK_URL=http://localhost:3000/api/auth/microsoft/callback
```