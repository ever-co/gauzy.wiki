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