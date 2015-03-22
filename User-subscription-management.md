# Automatic subscription management

Ludolph already provides basic subscription management, automatic handling is accept (limited by user list in config) all subscription requests.

## Users

List (comma-separated) of user jabber IDs that are authorized to run regular Ludolph commands. Leaving list empty means that everybody is allowed to run Ludolph commands. 

## Admins

List (comma-separated) of admin jabber IDs. Only admin is authorized to remove other users from Ludolph's roster. Leave this option empty to grant roster operations to everybody. You can use @users keyword in the config definition. Jabber ID in admins list have to be specified in users list as well.