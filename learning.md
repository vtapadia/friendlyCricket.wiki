Some important Learnings:

1. One can not user both SessionFacktory and EntityManager. That messes up big time.

1. PostgresSQL has reserved word user. So if you want to use it in a column definition or table name, you should force hibernate to put it in quotes. That can be done by using backslash in the name. e.g. @Column("\`name\`")