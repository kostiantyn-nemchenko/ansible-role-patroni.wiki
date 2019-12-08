##### `patroni_postgresql_version`
+ Description: Version of PostgreSQL to install
+ Default: `11`

##### `patroni_postgresql_exists`
+ Description: Whether or not to install PostgreSQL and related packages
+ Default: `false`

##### `patroni_config_dir`
+ Description:
+ Default: `/etc/patroni`

##### `patroni_system_user`
+ Description:
+ Default: `postgres`

##### `patroni_system_group`
+ Description:
+ Default: `postgres`

##### `patroni_exec_start_pre`
+ Description:
+ Default: `/bin/mkdir -m 2750 -p /var/run/postgresql/{{ patroni_postgresql_version }}-main.pg_stat_tmp`

##### `patroni_pip_packages`
+ Description:
+ Default: 
```
- { name: "setuptools",                 state: "latest",  umask: "0022", executable: "pip3" }
- { name: "patroni[{{ patroni_dcs }}]", state: "present", umask: "0022", executable: "pip3" }
```