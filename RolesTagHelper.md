This tag helper conditionally displays content given user role membership.

## Syntax

    <div include-roles="Users">Only members of Users role see this.</div>
    <div include-roles="Users,Admins">Only members of Users or Admins see this.</div>
    <div exclude-roles="Admins">Admins don't see this.</div>
    <div exclude-roles="?">Anonymous users don't see this.</div>
    <div include-roles="*">Anonymous users don't see this.</div>

### Attributes

This tag helper can be used on any element (ie. `div`, as seen above).

* **include-roles** - comma separated list of roles. Only users who are members of any of the roles see the content.
* **exclude-roles** - comma separated list of roles. Only users who are not members of any of the roles see the content.

## Notes

You may use both attributes on a single element. The `exclude-roles` takes precedence. For example:

    <div include-roles="Users" exclude-roles="External">
        Only users who are members of 'Users' role but not of
        'External' role see this.
    </div>

There are two special "roles" defined:

* `*` means all authenticated users
* `?` means all anonymous users