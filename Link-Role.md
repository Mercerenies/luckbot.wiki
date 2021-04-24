
# `!assignlinkrole [role]`

As a spam-prevention measure, Luckbot can forbid users from posting
links unless they have explicit permission to do so. Using
`!assignlinkrole` with a role argument will set the role that provides
this permission. Any user who does not have this role will not be
allowed to post links. If they attempt to do so, the post will be
deleted, the incident will be logged, and the user will be DMed.

Using `!assignlinkrole` with no argument disables this behavior.

This command is only usable by members with the "Administrator"
permission on the server.
