Notes on RBAC - Role-Based Access Control

- RBAC is a secure method of restricting account access to authorized users. 
- Enables account owners to add users and assign roles.
- Account owners can create up to 100 users

RBAC has two types of users:
- account owners: primary contact for the account and has full permissions
  - each account has a single account owner
- account user: A user who has been added by the account owner

The account owner can:
1. create new users
2. Modify existing users
3. Delete users
4. Make changes to contacts

Role:
- Describes the level of access associated with a user's account. 

Multiple product roles:
- Grant access to resources associated with multiple products.
  - full access: Full CRUD access
  - read-only access: can only view resources

Custom roles:
- enable account owners to assign users different permissions for different products
  - product:admin: full CRUD access
  - product:creator: create, read, and update
  - product:observer: read only

account roles:
- assigns following account roles to users who manage Rackspace customer account
  - Billing:admin: Full CRUD and payment resources
  - Billing:observer: Read only access to billing and payment resources

You should implement RBAC when:
- Minimize downtime and accidental changes to cloud resources
- Help prevent unauthorized access to cloud products
- Synchronize cloud products

RBAC is available to all rackspace customers through the cloud control panel