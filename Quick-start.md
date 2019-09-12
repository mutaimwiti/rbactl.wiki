### Quick start

##### Define permissions

```javascript
const { parsePermissions } = require('rbactl');

const permissions = parsePermissions({
  article: {
    '*': 'Full articles access',
    view: 'View articles',
    create: 'Create articles',
    update: 'Update articles',
    delete: 'Delete articles',
  },
  report: {
    '*': 'Full reports access',
    view: 'View reports',
    create: 'Create reports',
    update: 'Update reports',
    delete: 'Delete reports',
  },

  // ... more permissions ...
});
```

> See an actual example of this;
> [mongo](examples/mongo/app/permissions.js) or [postgres](examples/postgres/app/permissions).
>
> See [permissions documentation](DOCUMENTATION.md#permissions).

##### Define policies

```javascript
const policies = {
  article: {
    view: {
      any: [
        'article.view',
        'article.create',
        'article.update',
        'article.delete',
      ],
    },
    create: 'article.create',
    update: 'article.update',
    delete: 'article.delete',
  },

  report: {
    view: {
      any: ['report.view', 'report.create', 'report.update', 'report.delete'],
    },
    create: 'report.create',
    update: 'report.update',
    delete: 'report.delete',
  },

  // ... more policies ...
};
```

> See an actual example of this;
> [mongo](examples/mongo/app/policies.js) or [postgres](examples/postgres/app/policies).
>
> See [policies documentation](DOCUMENTATION.md#policies).

##### Define roles

Ideally, you will have a Role model that has a permissions property (array). This is just a simple static example.

```javascript
const roles = [
  {
    name: 'Basic',
    permissions: ['article.view'],
  },

  {
    name: 'Admin',
    permissions: ['article.create', 'article.update'],
  },

  {
    name: 'Super Admin',
    permissions: ['article.*'],
  },

  // ... more roles ...
];
```

> See an actual example of this;
> [mongo](examples/mongo/app/models/role.js) or [postgres](examples/postgres/app/models/role.js).

##### Define user permissions resolver

The user model should have a relationship with the roles model. This is required to determine the permissions of a
user.

```javascript
const User = {
  // ... other user model logic and properties

  /**
   * The definition of this function is down to your persistence
   * system.
   *
   * @returns {Array}
   */
  getPermissions() {
    let permissions = [];

    this.roles.forEach((role) => {
      permissions = permissions.concat(role.permissions);
    });

    return permissions;
  },

  // ... other user model logic and properties
};
```

> See an actual example of this;
> [mongo](examples/mongo/app/models/user.js) or [postgres](examples/postgres/app/models/user.js).

##### Define authentication middleware

This is a tiny snippet of the authorization middleware. It only shows the success case where the user object is added
to the `req` express object.

```javascript
const authenticate = async (req, res, next) => {
  // other authentication logic

  // make user object available to the next handlers
  req.user = authUserObject;
  next();

  // other authentication logic
};
```

> See an actual example of this;
> [mongo](examples/mongo/app/middleware/authenticate.js) or
> [postgres](examples/postgres/app/middleware/authenticate.js).

##### Define authorization middleware - can

```javascript
const { createCan } = require('rbactl');

const can = createCan(
  // the system policies
  policies,

  // user permissions resolver
  async (req) => req.user.getPermissions(),

  // unauthorized request handler
  (req, res) => {
    return res.status(403).json({
      message: `You are not authorized to perform this action.`,
    });
  },

  // authorization exception handler
  (req, res) => {
    return res.status(500).json({
      message: 'Sorry :( Something bad happened.',
    });
  },
);
```

> See an actual example of this;
> [mongo](examples/mongo/app/middleware/can.js) or [postgres](examples/postgres/app/middleware/can.js).
>
> See [authorization documentation](DOCUMENTATION.md#authorization).

##### Protect endpoints

```javascript
// assuming we have our simple app ...
const app = express();

app.get('/article/', authenticate, can('view', 'article'), () => {
  // user is allowed to view list of articles
});

app.post('/article/', authenticate, can('create', 'article'), () => {
  // user is allowed to create article
});

// ... the same pattern applies for other routes
```

> See an actual example of this;
> [mongo](examples/mongo/app/routes) or [postgres](examples/postgres/app/routes).