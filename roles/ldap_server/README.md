

openldap: how to append users of one ldap to groups in a second ldap without write acces to that second ldap using slapo-meta?
Use the config database for examples.

openldap how to append users of one ldap to groups in a second ldap without write acces to that second ldap using slapo-meta?
Use the memberof overlay and use the config database for examples.




ldapadd -Y EXTERNAL -H "ldapi://%2Fvar%2Frun%2Fslapd%2Fldapi" -f meta-01-modules.ldif



