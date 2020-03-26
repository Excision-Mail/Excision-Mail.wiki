Adding a alias is also a very easy task in AnsiMail, as easy as 1, 2, 3.

**NOTE**: Aliases can only be added by root.

**NOTE**: Usernames (and aliases) are of the form: "user@domain.tld". Do not forget to add the domain extension or you will be majorly messing things up.

1. First check that the current user database is sane and has no errors
```
ansimail userdb-check
```
2. Add the new alias for the user (but it will not be activated yet)
```
ansimail add-alias "alias@domain.tld" "user@domain.tld"
```
3. Activate the new alias
```
ansimail virtual-regen
rcctl restart smtpd dovecot
```

As easy as 1, 2, 3.