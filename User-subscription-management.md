# Automatic subscription management

Ludolph already provides basic subscription management. It automatically accepts all subscription requests (limited by user list in the config file).

## Users

List (comma-separated) of user jabber IDs that are authorized to run regular Ludolph commands. Leaving this list empty means that everybody is allowed to run Ludolph commands. 

## Admins

List (comma-separated) of admin jabber IDs. Only admin is authorized to remove other users from Ludolph's roster. Leave this option empty to grant roster operations to everybody. You can use @users keyword in the config definition. Jabber IDs in admin list must be specified in user list as well.