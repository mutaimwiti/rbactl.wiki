### Getting started

1. Install the library.

2. Define application permissions.

   Permissions can be defined in a single file or directory with each entity having its own file. This does not prevent
   you from defining it on an object on the fly.

3. Define application policies.

   Policies can be defined in a single file or directory with each entity having its own file. This does not prevent
   you from defining it on an object on the fly.

4. Add or update user and role models.

   The role model should have a property that stores permissions (an array). A relationship should exist such that a
   user can have many roles and a role can have many users. The user model should have a property or a function that
   returns the user's list of permissions based on their roles.

5. Add or update user and role control logic.

   This will allow management of roles and users on the application. It should achieve at least the following:

   - Creation of roles
   - Setting of role permissions
   - Setting of user roles

6. Add user sign up / creation logic

   This will allow for creation of user accounts.

7. Create your authentication middleware.

   Ideally, once the middleware identifies the user it should add the user object to the `req` object.

8. Create your authorization middleware creator.

   This will take an action and entity and return a middleware function that authorizes the action against the
   user permissions and system policies.

9. Apply both the authentication and authorization middleware as required on your routes.

10. Consider defining an authorization check method, `can`, on your user model.

    This can prove convenient if you still need to perform an authorization check without necessarily doing it at the
    routing level.