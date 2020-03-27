AnsiMail installs an `ansimail` command in `/usr/local/bin` to let you manage the user base in an orderly fashion.

This is a very powerful command with a lot of features but is heavily underdocumented for now.  
(This is the current biggest bug in the software and is the current top priority to fix.)

We try to document the `ansimail` command here and keep it in sync with the internal documentation.

**NOTE**: `ansimail` can only be run by root, but this is notified to you when you try to run it :)

**NOTE**: All users need to be written with the correct `@domain.tld` at the end, else you are going to majorly mess up the system. This check has unfortunately not been added as of now but is currently in the works.

How to use:
```
ansimail <sub-command> [options]
```

Possible sub-commands:
* `virtual-regen`: Regenerate the user database in a way which can now be loaded by all OpenBSD services.
   * **NOTE**: It is very important that you run the `userdb-check` before running this command, as this one assumes that your whole system is currently sane.
```
ansimail virtual-regen
```
* `userdb-check`: A very important tool that can save your hide countless times. This is a tool to be run prior to `virtual-regen` as this checks for inconsistencies in the users subsystem.
   * It performs multiple checks of various forms: alias duplication, password existences, inconsistent user existence without password, inconsistent password existence without users.
```
ansimail userdb-check
```
* `add-alias`: Creates an alias `alias@domain.tld` for user `user@domain.tld`.
   * All email sent to `alias@domain.tld" will be forwarded to "user@domain.tld"
   * "user@domain.tld" will be allowed to set the from address in their email as "alias@domain.tld". 
   * The new alias is not activated yet, you need to run the `virtual-regen` sub-command, as documented above.  
```
ansimail add-alias "alias@domain.tld" "user@domain.tld"
```
* `add-user`: Creates a new user `user@domain.tld`
   * The new user is not activated yet, you need to run the `virtual-regen` sub-command, as documented above.
```
ansimail add-user "user@domain.tld"
```
* `change-passwd`: Changes the password of the user "user@domain.tld"
    * The new password is not activated yet, you need to run the `virtual-regen` sub-command, as documented above.
```
ansimail change-passwd "user@domain.tld"
```
* `daily-report`: This is a command to be run by the system daily and an email is sent to the admin account with the statistics. This can be run manually if you want to just take a look.
```
ansimail daily-report
```
* `ensure-dkim`: Creates the DKIM signature for the domain.
   * **NOTE**: currently do not run it yourself, only used for internal workings.
```
ansimail ensure-dkim
```
* `ensure-gpg`: Creates the gpg heirarchy for the domain. If for some reason you messed up while installing a public certificate manually you can use this to fix the permissions of the base configuration. It regenerates the heirarchy, so that you have a valid working WKD. But it doesn't fix any other files and permissions that you installed manually.
```
ansimail ensure-gpg
```
* `fix-perms`: Fixes the permissions of all AnsiMail related folders, as the whole system is managed by an unprivileged account.
```
ansimail fix-perms
```
* `renew-certs`: Renew the certs for the domain from Let's Encrypt. This is run daily as a part of the maintenance so you shouldn't need to run it yourself, unless you have added a new subdomain or something thereof.
```
ansimail renew-certs
```
* `show-stats`: Show the current statistics of the mail system. This is run in the `daily-report` and generally doesn't need to be run yourself.
```
ansimail show-stats
```
