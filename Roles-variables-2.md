#### `patroni_postgresql_version`
Default value: `11`
Description: Version of PostgreSQL to install

#### `patroni_postgresql_exists`
Default value: `false`
Description: Whether or not to install PostgreSQL and related packages

#### `patroni_config_dir`
Default value: `/etc/patroni`
Description:

#### `patroni_system_user`
Default value: `postgres`
Description:

#### `patroni_system_group`
    Default: `postgres`

  Description:

#### `patroni_exec_start_pre`
Default value: `/bin/mkdir -m 2750 -p /var/run/postgresql/{{ patroni_postgresql_version }}-main.pg_stat_tmp`
Description:

#### `patroni_pip_packages`
Default value: 
```
- { name: "setuptools",                 state: "latest",  umask: "0022", executable: "pip3" }
- { name: "patroni[{{ patroni_dcs }}]", state: "present", umask: "0022", executable: "pip3" }
```
Description:
