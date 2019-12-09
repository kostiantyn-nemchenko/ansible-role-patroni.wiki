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
- {
    name: "setuptools",
    state: "latest",
    umask: "0022",
    executable: "pip3" 
  }
- {
    name: "patroni[{{ patroni_dcs }}]",
    state: "present",
    umask: "0022",
    executable: "pip3"
  }
```

##### `patroni_replication_username`
+ Description:
+ Default: `replicator`

##### `patroni_replication_password`
+ Description:
+ Default: `repuserpasswd`

##### `patroni_superuser_username`
+ Description:
+ Default: `postgres`

##### `patroni_superuser_password`
+ Description:
+ Default: `supersecretpostgrespasswd`

##### `patroni_scope`
+ Description:
+ Default: `main`

##### `patroni_namespace`
+ Description:
+ Default: `/service/`

##### `patroni_name`
+ Description:
+ Default: `{{ inventory_hostname }}`

##### `patroni_log_destination`
+ Description:
+ Default: `stderr`

##### `patroni_log_level`
+ Description:
+ Default: `INFO`

##### `patroni_log_format`
+ Description:
+ Default: `%(asctime)s %(levelname)s: %(message)s`

##### `patroni_log_dateformat`
+ Description:
+ Default: `""`

##### `patroni_log_max_queue_size`
+ Description:
+ Default: `1000`

##### `patroni_log_dir`
+ Description:
+ Default: `/var/log/patroni`

##### `patroni_log_file_num`
+ Description:
+ Default: `4`

##### `patroni_log_file_size`
+ Description:
+ Default: `25000000`

##### `patroni_log_loggers`
+ Description:
+ Default:
```
- { module: "patroni.postmaster", level: "WARNING" }
- { module: "urllib3",            level: "DEBUG"   }
```

##### `patroni_restapi_listen`
+ Description:
+ Default: `0.0.0.0:8008`

##### `patroni_restapi_connect_address`
+ Description:
+ Default: `{{ ansible_host }}:8008`

##### `patroni_restapi_certfile`
+ Description:
+ Default: `""`

##### `patroni_restapi_keyfile`
+ Description:
+ Default: `""`

##### `patroni_restapi_username`
+ Description:
+ Default: `""`

##### `patroni_restapi_password`
+ Description:
+ Default: `""`

##### `patroni_dcs`
+ Description:
+ Default: `etcd`

##### `patroni_dcs_exists`
+ Description:
+ Default: `true`

##### `patroni_etcd_host`
+ Description:
+ Default: `""`

##### `patroni_etcd_hosts`
+ Description:
+ Default: `127.0.0.1:2379`

##### `patroni_etcd_use_proxies`
+ Description:
+ Default: `false`

##### `patroni_etcd_url`
+ Description:
+ Default: `""`

##### `patroni_etcd_proxy`
+ Description:
+ Default: `""`

##### `patroni_etcd_srv`
+ Description:
+ Default: `""`

##### `patroni_etcd_protocol`
+ Description:
+ Default: `http`

##### `patroni_etcd_username`
+ Description:
+ Default: `""`

##### `patroni_etcd_password`
+ Description:
+ Default: `""`

##### `patroni_etcd_cacert`
+ Description:
+ Default: `""`

##### `patroni_etcd_cert`
+ Description:
+ Default: `""`

##### `patroni_etcd_key`
+ Description:
+ Default: `""`

##### `patroni_consul_host`
+ Description:
+ Default: `127.0.0.1:{{ patroni_consul_port \|default(8500) }}`

##### `patroni_consul_port`
+ Description:
+ Default: `8500`

##### `patroni_consul_url`
+ Description:
+ Default: `""`

##### `patroni_consul_scheme`
+ Description:
+ Default: `http`

##### `patroni_consul_token`
+ Description:
+ Default: `""`

##### `patroni_consul_verify`
+ Description:
+ Default: `""`

##### `patroni_consul_cacert`
+ Description:
+ Default: `""`

##### `patroni_consul_cert`
+ Description:
+ Default: `""`

##### `patroni_consul_key`
+ Description:
+ Default: `""`

##### `patroni_consul_dc`
+ Description:
+ Default: `""`

##### `patroni_consul_checks`
+ Description:
+ Default: `""`

##### `patroni_consul_register_service`
+ Description:
+ Default: `false`

##### `patroni_consul_service_check_interval`
+ Description:
+ Default: `5s`

##### `patroni_consul_consistency`
+ Description:
+ Default: `default`

##### `patroni_zookeeper_hosts`
+ Description:
+ Default: `127.0.0.1:2181`

##### `patroni_exhibitor_hosts` 
+ Description:
+ Default: `""`

##### `patroni_exhibitor_port`
+ Description:
+ Default: `""`

##### `patroni_exhibitor_poll_interval`
+ Description:
+ Default: `300`

##### `patroni_bootstrap_dcs_ttl`
+ Description:
+ Default: `30`

##### `patroni_bootstrap_dcs_loop_wait`
+ Description:
+ Default: `10`

##### `patroni_bootstrap_dcs_retry_timeout`
+ Description:
+ Default: `10`

##### `patroni_bootstrap_dcs_maximum_lag_on_failover`
+ Description:
+ Default: `1048576`

##### `patroni_bootstrap_dcs_master_start_timeout`
+ Description:
+ Default: `300`

##### `patroni_bootstrap_dcs_synchronous_mode`
+ Description:
+ Default: `false`

##### `patroni_bootstrap_dcs_check_timeline`
+ Description:
+ Default: `false`

##### `patroni_bootstrap_dcs_standby_cluster`
+ Description:
+ Default:
```
- { option: "host",                     value: "" } 
- { option: "port",                     value: "" }
- { option: "primary_slot_name",        value: "" }
- { option: "create_replica_methods",   value: "" }
- { option: "restore_command",          value: "" }
- { option: "archive_cleanup_command",  value: "" }
- { option: "recovery_min_apply_delay", value: "" }
```

##### `patroni_bootstrap_dcs_postgresql_use_pg_rewind`
+ Description:
+ Default: `false`

##### `patroni_bootstrap_dcs_postgresql_use_slots`
+ Description:
+ Default: `true`

##### `patroni_bootstrap_dcs_postgresql_parameters`
+ Description:
+ Default:
```
- { option: "max_connections",           value: "100" }
- { option: "max_locks_per_transaction", value: "64" }
- { option: "max_worker_processes",      value: "8" }
- { option: "max_prepared_transactions", value: "0" }
- { option: "wal_level",                 value: "replica" }
- { option: "wal_log_hints",             value: "on" }
- { option: "track_commit_timestamp",    value: "off" }
- { option: "max_wal_senders",           value: "10" }
- { option: "max_replication_slots",     value: "10" }
- { option: "wal_keep_segments",         value: "8" }
```

##### `patroni_bootstrap_dcs_postgresql_recovery_conf`
+ Description:
+ Default: `[]`

##### `patroni_bootstrap_dcs_postgresql_pg_hba`
+ Description:
+ Default: `[]`

##### `patroni_bootstrap_dcs_slots`
+ Description:
+ Default: `[]`

##### `patroni_bootstrap_method_name`
+ Description:
+ Default: `""`

##### `patroni_bootstrap_method_command`
+ Description:
+ Default: `""`

##### `patroni_bootstrap_method_keep_existing_recovery_conf`
+ Description:
+ Default: `false`

##### `patroni_bootstrap_method_recovery_conf`
+ Description:
+ Default: `[]`

##### `patroni_bootstrap_initdb`
+ Description:
+ Default: 
```
- { option: "encoding", value: "UTF8" }
- { option: "data-checksums" }
```

##### `patroni_bootstrap_pg_hba`
+ Description:
+ Default: `[]`

##### `patroni_bootstrap_post_bootstrap`
+ Description:
+ Default: `""`

##### `patroni_bootstrap_post_init`
+ Description:
+ Default: `""`

##### `patroni_bootstrap_users`
+ Description:
+ Default:
```
- {
    name: "{{ patroni_superuser_username }}",
    password: "{{ patroni_superuser_password }}",
    options: []
  }
- {
    name: "{{ patroni_replication_username }}",
    password: "{{ patroni_replication_password }}",
    options: ['replication']
  }
```

##### `patroni_postgresql_use_unix_socket`
+ Description:
+ Default: `true`

##### `patroni_postgresql_listen`
+ Description:
+ Default: `0.0.0.0:5432`

##### `patroni_postgresql_connect_address`
+ Description:
+ Default: `{{ ansible_host }}:5432`

##### `patroni_postgresql_authentication`
+ Description:
+ Default:
```
- {
    type: "superuser",
    username: "{{ patroni_superuser_username }}",
    password: "{{ patroni_superuser_password }}"
  }
- {
    type: "replication", 
    username: "{{ patroni_replication_username }}",
    password: "{{ patroni_replication_password }}"
  }
```

##### `patroni_postgresql_callbacks`
+ Description:
+ Default:
```
- { event: "on_reload", script: "" }
- { event: "on_restart", script: "" }
- { event: "on_role_change", script: "" }
- { event: "on_start", script: "" }
- { event: "on_stop", script: "" }
```

##### `patroni_postgresql_create_replica_methods`
+ Description:
+ Default: `['basebackup']`

##### `patroni_postgresql_pgbackrest`
+ Description:
+ Default: `[]`

##### `patroni_postgresql_wal_e`
+ Description:
+ Default: `[]`

##### `patroni_postgresql_basebackup`
+ Description:
+ Default: `[]`

##### `patroni_postgresql_recovery_conf`
+ Description:
+ Default: `[]`

##### `patroni_postgresql_custom_conf`
+ Description:
+ Default: `""`

##### `patroni_postgresql_parameters`
+ Description:
+ Default: `[{ option: "unix_socket_directories", value: "/var/run/postgresql" }]`

##### `patroni_postgresql_pg_hba`
+ Description:
+ Default: `[]`

##### `patroni_postgresql_pg_ctl_timeout`
+ Description:
+ Default: `60`

##### `patroni_postgresql_remove_data_directory_on_rewind_failure`
+ Description:
+ Default: `false`

##### `patroni_postgresql_remove_data_directory_on_diverged_timelines`
+ Description:
+ Default: `false`

##### `patroni_watchdog_mode`
+ Description:
+ Default: `automatic`

##### `patroni_watchdog_device`
+ Description:
+ Default: `/dev/watchdog`

##### `patroni_watchdog_safety_margin`
+ Description:
+ Default: `5`

##### `patroni_tags`
+ Description:
+ Default:
```
- { name: "nofailover",    value: "false" }
- { name: "noloadbalance", value: "false" }
- { name: "clonefrom",     value: "false" }
- { name: "nosync",        value: "false" }
- { name: "replicatefrom", value: "" }
```