#### Role variables

| Variable | Default | Description |
|:-------------------------|:---|:---|
| `patroni_postgresql_version` | `11` | Version of PostgreSQL to install |
| `patroni_postgresql_exists` | `false` | Whether or not to install PostgreSQL and related packages |
| `patroni_config_dir` | `/etc/patroni` | |
| `patroni_system_user` | `postgres` | |
| `patroni_system_group` | `postgres` | |
| `patroni_exec_start_pre` | `/bin/mkdir -m 2750 -p /var/run/postgresql/{{ patroni_postgresql_version }}-main.pg_stat_tmp` | |
| `patroni_pip_packages` | `[{ name: "setuptools", state: "latest", umask: "0022", executable: "pip3" }`,`{ name: "patroni[{{ patroni_dcs }}]", state: "present", umask: "0022", executable: "pip3" }]` | |
| `patroni_replication_username` | `replicator` | |
| `patroni_replication_password` | `repuserpasswd` | |
| `patroni_superuser_username` | `postgres` | |
| `patroni_superuser_password` | `supersecretpostgrespasswd` | |
| `patroni_scope` | `main` | |
| `patroni_namespace` | `/service/` | |
| `patroni_name` | `{{ inventory_hostname }}` | |
| `patroni_log_destination` | `stderr` | |
| `patroni_log_level` | `INFO` | |
| `patroni_log_format` | `%(asctime)s %(levelname)s: %(message)s` | |
| `patroni_log_dateformat` | `""` | |
| `patroni_log_max_queue_size` | `1000` | |
| `patroni_log_dir` | `/var/log/patroni` | |
| `patroni_log_file_num` | `4` | |
| `patroni_log_file_size` | `25000000` | |
| `patroni_log_loggers` | `[{ module: "patroni.postmaster", level: "WARNING" }`,`{ module: "urllib3",            level: "DEBUG" }]` | |
| `patroni_restapi_listen` | `0.0.0.0:8008` | |
| `patroni_restapi_connect_address` | `{{ ansible_host }}:8008` | |
| `patroni_restapi_certfile` | `""` | |
| `patroni_restapi_keyfile` | `""` | |
| `patroni_restapi_username` | `""` | |
| `patroni_restapi_password` | `""` | |
| `patroni_dcs` | `etcd` | |
| `patroni_dcs_exists` | `true` | |
| `patroni_etcd_host` | `""` | |
| `patroni_etcd_hosts` | `127.0.0.1:2379` | |
| `patroni_etcd_use_proxies` | `false` | |
| `patroni_etcd_url` | `""` | |
| `patroni_etcd_proxy` | `""` | |
| `patroni_etcd_srv` | `""` | |
| `patroni_etcd_protocol` | `http` | |
| `patroni_etcd_username` | `""` | |
| `patroni_etcd_password` | `""` | |
| `patroni_etcd_cacert` | `""` | |
| `patroni_etcd_cert` | `""` | |
| `patroni_etcd_key` | `""` | |
| `patroni_consul_host` | `127.0.0.1:{{ patroni_consul_port \|default(8500) }}` | |
| `patroni_consul_port` | `8500` | |
| `patroni_consul_url` | `""` | |
| `patroni_consul_scheme` | `http` | |
| `patroni_consul_token` | `""` | |
| `patroni_consul_verify` | `""` | |
| `patroni_consul_cacert` | `""` | |
| `patroni_consul_cert` | `""` | |
| `patroni_consul_key` | `""` | |
| `patroni_consul_dc` | `""` | |
| `patroni_consul_checks` | `""` | |
| `patroni_consul_register_service` | `false` | |
| `patroni_consul_service_check_interval` | `5s` | |
| `patroni_consul_consistency` | `default` | |
| `patroni_zookeeper_hosts` | `127.0.0.1:2181` | |
| `patroni_exhibitor_hosts` | `""` | | 
| `patroni_exhibitor_port` | `""` | |
| `patroni_exhibitor_poll_interval` | `300` | |
| `patroni_bootstrap_dcs_ttl` | `30` | |
| `patroni_bootstrap_dcs_loop_wait` | `10` | |
| `patroni_bootstrap_dcs_retry_timeout` | `10` | |
| `patroni_bootstrap_dcs_maximum_lag_on_failover` | `1048576` | |
| `patroni_bootstrap_dcs_master_start_timeout` | `300` | |
| `patroni_bootstrap_dcs_synchronous_mode` | `false` | |
| `patroni_bootstrap_dcs_check_timeline` | `false` | |
| `patroni_bootstrap_dcs_standby_cluster` | `[{ option: "host", value: "" }, { option: "port", value: "" }, { option: "primary_slot_name", value: "" }, { option: "create_replica_methods", value: "" }, { option: "restore_command", value: "" }, { option: "archive_cleanup_command", value: "" }, { option: "recovery_min_apply_delay", value: "" }]` | |
| `patroni_bootstrap_dcs_postgresql_use_pg_rewind` | `false` | |
| `patroni_bootstrap_dcs_postgresql_use_slots` | `true` | |
| `patroni_bootstrap_dcs_postgresql_parameters` | `[{ option: "max_connections", value: "100" }, { option: "max_locks_per_transaction", value: "64" }, { option: "max_worker_processes", value: "8" }, { option: "max_prepared_transactions", value: "0" }, { option: "wal_level", value: "replica" }, { option: "wal_log_hints", value: "on" }, { option: "track_commit_timestamp", value: "off" }, { option: "max_wal_senders", value: "10" }, { option: "max_replication_slots", value: "10" }, { option: "wal_keep_segments", value: "8" }]` | |
| `patroni_bootstrap_dcs_postgresql_recovery_conf` | `[]` | |
| `patroni_bootstrap_dcs_postgresql_pg_hba` | `[]` | |
| `patroni_bootstrap_dcs_slots` | `[]` | |
| `patroni_bootstrap_method_name` | `""` | |
| `patroni_bootstrap_method_command` | `""` | |
| `patroni_bootstrap_method_keep_existing_recovery_conf` | `false` | |
| `patroni_bootstrap_method_recovery_conf` | `[]` | |
| `patroni_bootstrap_initdb` | `[{ option: "encoding", value: "UTF8" }, { option: "data-checksums" }]` | |
| `patroni_bootstrap_pg_hba` | `[]` | |
| `patroni_bootstrap_post_bootstrap` | `""` | |
| `patroni_bootstrap_post_init` | `""` | |
| `patroni_bootstrap_users` | `[{ name: "{{ patroni_superuser_username }}", password: "{{ patroni_superuser_password }}", options: [] }, { name: "{{ patroni_replication_username }}", password: "{{ patroni_replication_password }}", options: ['replication'] }]` | |
| `patroni_postgresql_use_unix_socket` | `true` | |
| `patroni_postgresql_listen` | `0.0.0.0:5432` | |
| `patroni_postgresql_connect_address` | `{{ ansible_host }}:5432` | |
| `patroni_postgresql_authentication` | `[{ type: "superuser", username: "{{ patroni_superuser_username }}",   password: "{{ patroni_superuser_password }}" }, { type: "replication", username: "{{ patroni_replication_username }}", password: "{{ patroni_replication_password }}" }]` | |
| `patroni_postgresql_callbacks` | `[{ event: "on_reload", script: "" }, { event: "on_restart", script: "" }, { event: "on_role_change", script: "" }, { event: "on_start", script: "" }, { event: "on_stop", script: "" }]` | |
| `patroni_postgresql_create_replica_methods` | `['basebackup']` | |
| `patroni_postgresql_pgbackrest` | `[]` | |
| `patroni_postgresql_wal_e` | `[]` | |
| `patroni_postgresql_basebackup` | `[]` | |
| `patroni_postgresql_recovery_conf` | `[]` | |
| `patroni_postgresql_custom_conf` | `""` | |
| `patroni_postgresql_parameters` | `[{ option: "unix_socket_directories", value: "/var/run/postgresql" }]` | |
| `patroni_postgresql_pg_hba` | `[]` | |
| `patroni_postgresql_pg_ctl_timeout` | `60` | |
| `patroni_postgresql_remove_data_directory_on_rewind_failure` | `false` | |
| `patroni_postgresql_remove_data_directory_on_diverged_timelines` | `false` | |
| `patroni_watchdog_mode` | `automatic` | |
| `patroni_watchdog_device` | `/dev/watchdog` | |
| `patroni_watchdog_safety_margin` | `5` | |
| `patroni_tags` | `[{ name: "nofailover", value: "false" }, { name: "noloadbalance", value: "false" }, { name: "clonefrom", value: "false" }, { name: "nosync", value: "false" }, { name: "replicatefrom", value: "" }]` | |