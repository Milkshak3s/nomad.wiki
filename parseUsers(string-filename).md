Parses a list of users with the following format:

`
Administrators
[admin user names]
Users
[normal user names]
`

Executes different commands based on the user group.

Arguments:

`string filename: Path to userlist file`

> TODO: Accept specified commands as arguments, e.e. parseUsers(userlist, adminCmd(), userCmd())