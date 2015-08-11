Here's an example of the output from an install on Ubuntu 15.04 dvd install

`
iben@iben-GB-BXi7-5500:~$ sudo apt-get install puppet -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
puppet is already the newest version.
The following packages were automatically installed and are no longer required:
  linux-headers-3.19.0-15 linux-headers-3.19.0-15-generic
  linux-image-3.19.0-15-generic linux-image-extra-3.19.0-15-generic
Use 'apt-get autoremove' to remove them.
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
iben@iben-GB-BXi7-5500:~$ sudo puppet module install openstack/keystone --version ">=6.0.0 <7.0.0"
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ openstack-keystone (v6.0.0)
  ├─┬ openstack-openstacklib (v6.0.0)
  │ ├─┬ puppetlabs-mysql (v3.5.0)
  │ │ └── nanliu-staging (v1.0.3)
  │ ├─┬ puppetlabs-postgresql (v3.4.2)
  │ │ └── puppetlabs-firewall (v1.7.0)
  │ └─┬ puppetlabs-rabbitmq (v5.2.3)
  │   └── puppetlabs-apt (v1.8.0)
  ├─┬ puppetlabs-apache (v1.6.0)
  │ ├── puppetlabs-concat (v1.2.4)
  │ └── puppetlabs-stdlib (v4.7.0)
  └── puppetlabs-inifile (v1.4.1)
iben@iben-GB-BXi7-5500:~$ sudo puppet module install openstack/glance --version ">=6.0.0 <7.0.0"
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ openstack-glance (v6.0.0)
  ├── openstack-keystone (v6.0.0)
  ├── openstack-openstacklib (v6.0.0)
  ├── puppetlabs-inifile (v1.4.1)
  └── puppetlabs-stdlib (v4.7.0)
iben@iben-GB-BXi7-5500:~$ sudo puppet module install openstack/cinder --version ">=6.0.0 <7.0.0"
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ openstack-cinder (v6.0.0)
  ├─┬ dprince-qpid (v1.0.2)
  │ └── puppetlabs-stdlib (v4.7.0)
  ├── openstack-keystone (v6.0.0)
  ├── openstack-openstacklib (v6.0.0)
  ├── puppetlabs-inifile (v1.4.1)
  └── puppetlabs-rabbitmq (v5.2.3)
iben@iben-GB-BXi7-5500:~$ sudo puppet module install openstack/nova --version ">=6.0.0 <7.0.0"
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ openstack-nova (v6.0.0)
  ├── dprince-qpid (v1.0.2)
  ├── duritong-sysctl (v0.0.11)
  ├── openstack-cinder (v6.0.0)
  ├── openstack-glance (v6.0.0)
  ├── openstack-keystone (v6.0.0)
  ├── openstack-openstacklib (v6.0.0)
  ├── puppetlabs-inifile (v1.4.1)
  ├── puppetlabs-rabbitmq (v5.2.3)
  └── puppetlabs-stdlib (v4.7.0)
iben@iben-GB-BXi7-5500:~$ sudo puppet module install openstack/neutron --version ">=6.0.0 <7.0.0"
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ openstack-neutron (v6.0.0)
  ├── duritong-sysctl (v0.0.11)
  ├── openstack-keystone (v6.0.0)
  ├── openstack-nova (v6.0.0)
  ├── openstack-openstacklib (v6.0.0)
  ├── openstack-vswitch (v2.0.0)
  ├── puppetlabs-inifile (v1.4.1)
  └── puppetlabs-stdlib (v4.7.0)
iben@iben-GB-BXi7-5500:~$ sudo puppet module install example42/network
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ example42-network (v3.1.22)
  ├── example42-stdmod (v0.0.4)
  ├── puppetlabs-concat (v1.2.4)
  └── puppetlabs-stdlib (v4.7.0)
iben@iben-GB-BXi7-5500:~$ sudo puppet module install saz/memcached
Notice: Preparing to install into /etc/puppet/modules ...
Notice: Downloading from https://forgeapi.puppetlabs.com ...
Notice: Installing -- do not interrupt ...
/etc/puppet/modules
└─┬ saz-memcached (v2.8.1)
  ├── puppetlabs-firewall (v1.7.0)
  └── puppetlabs-stdlib (v4.7.0)
iben@iben-GB-BXi7-5500:~$ sudo puppet apply --verbose openstack-aio-ubuntu-single-nic.pp
Info: Loading facts
Info: Loading facts
Info: Loading facts
Info: Loading facts
Info: Loading facts
Info: Loading facts
Warning: Config file /etc/puppet/hiera.yaml not found, using Hiera defaults
Warning: Scope(Class[Glance::Api]): The auth_host parameter is deprecated. Please use auth_uri and identity_uri instead.
Warning: Scope(Class[Glance::Api]): The auth_port parameter is deprecated. Please use auth_uri and identity_uri instead.
Warning: Scope(Class[Glance::Api]): The auth_protocol parameter is deprecated. Please use auth_uri and identity_uri instead.
Warning: Scope(Class[Glance::Registry]): The auth_host parameter is deprecated. Please use auth_uri and identity_uri instead.
Warning: Scope(Class[Glance::Registry]): The auth_port parameter is deprecated. Please use auth_uri and identity_uri instead.
Warning: Scope(Class[Glance::Registry]): The auth_protocol parameter is deprecated. Please use auth_uri and identity_uri instead.
Warning: Scope(Class[Nova::Vncproxy::Common]): Could not look up qualified variable '::nova::vncproxy::host'; class ::nova::vncproxy has not been evaluated
Warning: Scope(Class[Nova::Vncproxy::Common]): Could not look up qualified variable '::nova::vncproxy::vncproxy_protocol'; class ::nova::vncproxy has not been evaluated
Warning: Scope(Class[Nova::Vncproxy::Common]): Could not look up qualified variable '::nova::vncproxy::port'; class ::nova::vncproxy has not been evaluated
Warning: Scope(Class[Nova::Vncproxy::Common]): Could not look up qualified variable '::nova::vncproxy::vncproxy_path'; class ::nova::vncproxy has not been evaluated
Notice: Compiled catalog for iben-gb-bxi7-5500.ibenit.com in environment production in 3.66 seconds
Warning: The tenant parameter is deprecated and will be removed in the future. Please use keystone_user_role to assign a user to a project.
Warning: The ignore_default_tenant parameter is deprecated and will be removed in the future.
Info: Applying configuration version '1439271541'
Notice: /Stage[main]/Concat::Setup/File[/var/lib/puppet/concat]/ensure: created
Notice: /Stage[main]/Concat::Setup/File[/var/lib/puppet/concat/bin]/ensure: created
Notice: /Stage[main]/Concat::Setup/File[/var/lib/puppet/concat/bin/concatfragments.rb]/ensure: defined content as '{md5}b684db0eac243553a6a79365119a363d'
Notice: /Stage[main]/Main/File[/root/keystonerc_demo]/ensure: created
Notice: /Stage[main]/Staging/File[/opt/staging]/ensure: created
Notice: Local IP: 192.168.247.121
Notice: /Stage[main]/Main/Notify[Local IP: 192.168.247.121]/message: defined 'message' as 'Local IP: 192.168.247.121'
Notice: Netmask: 255.255.255.0
Notice: /Stage[main]/Main/Notify[Netmask: 255.255.255.0]/message: defined 'message' as 'Netmask: 255.255.255.0'
Notice: Gateway: 192.168.247.26

Notice: /Stage[main]/Main/Notify[Gateway: 192.168.247.26
]/message: defined 'message' as 'Gateway: 192.168.247.26
'
Notice: /Stage[main]/Rabbitmq::Repo::Apt/Apt::Source[rabbitmq]/Apt::Key[Add key: F78372A06FF50C80464FC1B4F7B8CEA6056E8E56 from Apt::Source rabbitmq]/Apt_key[Add key: F78372A06FF50C80464FC1B4F7B8CEA6056E8E56 from Apt::Source rabbitmq]/ensure: created
Notice: /Stage[main]/Apt/File[sources.list]/mode: mode changed '0664' to '0644'
Info: /Stage[main]/Apt/File[sources.list]: Scheduling refresh of Exec[apt_update]
Notice: /Stage[main]/Rabbitmq::Repo::Apt/Apt::Source[rabbitmq]/File[rabbitmq.list]/ensure: created
Info: /Stage[main]/Rabbitmq::Repo::Apt/Apt::Source[rabbitmq]/File[rabbitmq.list]: Scheduling refresh of Exec[apt_update]
Info: Computing checksum on file /etc/apt/apt.conf.d/15update-stamp
Info: /Stage[main]/Apt/File[/etc/apt/apt.conf.d/15update-stamp]: Filebucketed /etc/apt/apt.conf.d/15update-stamp to puppet with sum b9de0ac9e2c9854b1bb213e362dc4e41
Notice: /Stage[main]/Apt/File[/etc/apt/apt.conf.d/15update-stamp]/content: content changed '{md5}b9de0ac9e2c9854b1bb213e362dc4e41' to '{md5}4355b3e7824866a503fc221621fc65ba'
Notice: /Stage[main]/Main/File[/root/keystonerc_admin]/ensure: created
Notice: /Stage[main]/Nova::Utilities/File[guestfs.seed]/ensure: created
Notice: /Stage[main]/Main/File[/var/lib/cinder]/ensure: created
Notice: /Stage[main]/Main/Exec[create_cinder_lvm_loopback_file]/returns: executed successfully
Notice: /Stage[main]/Main/File_line[create_cinder_lvm_loopback_file_rc_local]/ensure: created
Notice: /Stage[main]/Main/File_line[rc_local_remove_exit]/ensure: removed
Notice: /Stage[main]/Main/Apt::Source[ubuntu-cloud]/File[ubuntu-cloud.list]/ensure: created
Info: /Stage[main]/Main/Apt::Source[ubuntu-cloud]/File[ubuntu-cloud.list]: Scheduling refresh of Exec[apt_update]
Info: /Stage[main]/Main/Apt::Source[ubuntu-cloud]/File[ubuntu-cloud.list]: Scheduling refresh of Exec[Required packages: 'ubuntu-cloud-keyring' for ubuntu-cloud]
Notice: /Stage[main]/Main/Apt::Source[ubuntu-cloud]/Exec[Required packages: 'ubuntu-cloud-keyring' for ubuntu-cloud]: Triggered 'refresh' from 1 events
Notice: /Stage[main]/Apt::Update/Exec[apt_update]: Triggered 'refresh' from 3 events
Notice: /Stage[main]/Main/Exec[apt-update]/returns: executed successfully
Notice: /Stage[main]/Keystone::Python/Package[python-keystone]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova::Utilities/Package[euca2ools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Cinder::Api/Package[cinder-api]/ensure: ensure changed 'purged' to 'present'
Info: /Package[cinder-api]: Scheduling refresh of Exec[cinder-manage db_sync]
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Package[tgt]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Mysql::Client::Install/Package[mysql_client]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Mysql::Bindings::Python/Package[python-mysqldb]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Memcached/Package[memcached]/ensure: ensure changed 'purged' to 'present'
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install openswan' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
Package openswan is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source

E: Package 'openswan' has no installation candidate
Error: /Stage[main]/Neutron::Agents::Vpnaas/Package[openswan]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install openswan' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
Package openswan is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source
E: Package 'openswan' has no installation candidate
Notice: /Stage[main]/Nova::Utilities/Package[screen]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova/Package[python-nova]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::Lbaas/Package[haproxy]/ensure: ensure changed 'purged' to 'present'
Info: Package[libguestfs-tools](provider=apt): Preseeding /var/run/guestfs.seed to debconf-set-selections
Notice: /Stage[main]/Nova::Utilities/Package[libguestfs-tools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova/Package[nova-common]/ensure: ensure changed 'purged' to 'present'
Info: /Package[nova-common]: Scheduling refresh of Exec[nova-db-sync]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_auth_url]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_auth_url]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/network_api_class]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/network_api_class]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/force_raw_images]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/force_raw_images]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/debug]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/log_dir]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/log_dir]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/amqp_durable_queues]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/amqp_durable_queues]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/extension_sync_interval]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/extension_sync_interval]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/vncserver_proxyclient_address]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/vncserver_proxyclient_address]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/notify_api_faults]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/notify_api_faults]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_username]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_username]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute::Libvirt/Package[nova-compute-kvm]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_userid]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_tenant_name]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_tenant_name]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/notification_driver]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/notification_driver]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/compute_manager]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/compute_manager]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Objectstore/Nova_config[DEFAULT/s3_listen]/ensure: created
Info: /Stage[main]/Nova::Objectstore/Nova_config[DEFAULT/s3_listen]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_password]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/inject_partition]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/inject_partition]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Vncproxy/Nova_config[DEFAULT/novncproxy_host]/ensure: created
Info: /Stage[main]/Nova::Vncproxy/Nova_config[DEFAULT/novncproxy_host]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/inject_password]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/inject_password]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/report_interval]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/report_interval]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/File[/var/log/nova]/group: group changed 'nova' to 'adm'
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_ha_queues]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/security_group_api]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/security_group_api]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Db/Nova_config[database/idle_timeout]/ensure: created
Info: /Stage[main]/Nova::Db/Nova_config[database/idle_timeout]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Consoleauth/Nova::Generic_service[consoleauth]/Package[nova-consoleauth]/ensure: ensure changed 'purged' to 'present'
Info: /Package[nova-consoleauth]: Scheduling refresh of Service[nova-consoleauth]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/vnc_keymap]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/vnc_keymap]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/url_timeout]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/url_timeout]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/vnc_enabled]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/vnc_enabled]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_virtual_host]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[glance/api_servers]/ensure: created
Info: /Stage[main]/Nova/Nova_config[glance/api_servers]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_port]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/image_service]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/image_service]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron/Package[neutron]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::Metadata/Package[neutron-metadata]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/auth_region]/value: value changed 'RegionOne' to 'G14Classified'
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/auth_region]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/admin_user]/value: value changed '%SERVICE_USER%' to 'neutron'
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/admin_user]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/auth_url]/value: value changed 'http://localhost:5000/v2.0' to 'http://192.168.247.121:35357/v2.0'
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/auth_url]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/metadata_backlog]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/metadata_backlog]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Agents::Metering/Package[neutron-metering-agent]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/report_interval]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/report_interval]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/use_namespaces]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/use_namespaces]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/metadata_workers]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/metadata_workers]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/nova_metadata_ip]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/nova_metadata_ip]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/heal_instance_info_cache_interval]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/heal_instance_info_cache_interval]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/firewall_driver]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/firewall_driver]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Nova::Vncproxy/Nova_config[DEFAULT/novncproxy_port]/ensure: created
Info: /Stage[main]/Nova::Vncproxy/Nova_config[DEFAULT/novncproxy_port]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Mysql::Server::Install/Package[mysql-server]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_password]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/admin_password]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Db/Nova_config[database/connection]/ensure: created
Info: /Stage[main]/Nova::Db/Nova_config[database/connection]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/cpu_mode]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/cpu_mode]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_host]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Utilities/Package[curl]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/reserved_host_memory_mb]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/reserved_host_memory_mb]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/default_availability_zone]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/default_availability_zone]: Scheduling refresh of Exec[post-nova_config]
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install rabbitmq-server' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
The following packages were automatically installed and are no longer required:
  linux-headers-3.19.0-15 linux-headers-3.19.0-15-generic
  linux-image-3.19.0-15-generic linux-image-extra-3.19.0-15-generic
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  erlang-asn1 erlang-base erlang-corba erlang-crypto erlang-diameter
  erlang-edoc erlang-eldap erlang-erl-docgen erlang-eunit erlang-ic
  erlang-inets erlang-mnesia erlang-nox erlang-odbc erlang-os-mon
  erlang-parsetools erlang-percept erlang-public-key erlang-runtime-tools
  erlang-snmp erlang-ssh erlang-ssl erlang-syntax-tools erlang-tools
  erlang-webtool erlang-xmerl libodbc1 libsctp1 lksctp-tools
Suggested packages:
  erlang erlang-manpages erlang-doc xsltproc fop erlang-ic-java
  erlang-observer libmyodbc odbc-postgresql tdsodbc unixodbc-bin
The following NEW packages will be installed:
  erlang-asn1 erlang-base erlang-corba erlang-crypto erlang-diameter
  erlang-edoc erlang-eldap erlang-erl-docgen erlang-eunit erlang-ic
  erlang-inets erlang-mnesia erlang-nox erlang-odbc erlang-os-mon
  erlang-parsetools erlang-percept erlang-public-key erlang-runtime-tools
  erlang-snmp erlang-ssh erlang-ssl erlang-syntax-tools erlang-tools
  erlang-webtool erlang-xmerl libodbc1 libsctp1 lksctp-tools rabbitmq-server
0 upgraded, 30 newly installed, 0 to remove and 0 not upgraded.
Need to get 23.2 MB of archives.
After this operation, 41.1 MB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu/ vivid/main libodbc1 amd64 2.3.1-3 [176 kB]
Get:2 http://www.rabbitmq.com/debian/ testing/main rabbitmq-server all 3.5.4-1 [4177 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu/ vivid/main libsctp1 amd64 1.0.16+dfsg-2 [8414 B]
Get:4 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-base amd64 1:17.3-dfsg-3ubuntu1 [6776 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-asn1 amd64 1:17.3-dfsg-3ubuntu1 [756 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-mnesia amd64 1:17.3-dfsg-3ubuntu1 [661 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-runtime-tools amd64 1:17.3-dfsg-3ubuntu1 [167 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-crypto amd64 1:17.3-dfsg-3ubuntu1 [108 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-public-key amd64 1:17.3-dfsg-3ubuntu1 [513 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-ssl amd64 1:17.3-dfsg-3ubuntu1 [582 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-inets amd64 1:17.3-dfsg-3ubuntu1 [743 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-corba amd64 1:17.3-dfsg-3ubuntu1 [2233 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-syntax-tools amd64 1:17.3-dfsg-3ubuntu1 [296 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-diameter amd64 1:17.3-dfsg-3ubuntu1 [619 kB]
Get:15 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-xmerl amd64 1:17.3-dfsg-3ubuntu1 [968 kB]
Get:16 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-edoc amd64 1:17.3-dfsg-3ubuntu1 [305 kB]
Get:17 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-eldap amd64 1:17.3-dfsg-3ubuntu1 [93.8 kB]
Get:18 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-erl-docgen amd64 1:17.3-dfsg-3ubuntu1 [135 kB]
Get:19 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-eunit amd64 1:17.3-dfsg-3ubuntu1 [137 kB]
Get:20 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-ic amd64 1:17.3-dfsg-3ubuntu1 [819 kB]
Get:21 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-odbc amd64 1:17.3-dfsg-3ubuntu1 [50.7 kB]
Get:22 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-snmp amd64 1:17.3-dfsg-3ubuntu1 [1528 kB]
Get:23 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-os-mon amd64 1:17.3-dfsg-3ubuntu1 [95.4 kB]
Get:24 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-parsetools amd64 1:17.3-dfsg-3ubuntu1 [156 kB]
Get:25 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-percept amd64 1:17.3-dfsg-3ubuntu1 [136 kB]
Get:26 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-ssh amd64 1:17.3-dfsg-3ubuntu1 [364 kB]
Get:27 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-webtool amd64 1:17.3-dfsg-3ubuntu1 [39.7 kB]
Get:28 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-tools amd64 1:17.3-dfsg-3ubuntu1 [507 kB]
Get:29 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-nox all 1:17.3-dfsg-3ubuntu1 [18.1 kB]
Get:30 http://us.archive.ubuntu.com/ubuntu/ vivid/main lksctp-tools amd64 1.0.16+dfsg-2 [41.9 kB]
Fetched 23.2 MB in 3min 14s (119 kB/s)
Selecting previously unselected package libodbc1:amd64.
(Reading database ... 253732 files and directories currently installed.)
Preparing to unpack .../libodbc1_2.3.1-3_amd64.deb ...
Unpacking libodbc1:amd64 (2.3.1-3) ...
Selecting previously unselected package libsctp1:amd64.
Preparing to unpack .../libsctp1_1.0.16+dfsg-2_amd64.deb ...
Unpacking libsctp1:amd64 (1.0.16+dfsg-2) ...
Selecting previously unselected package erlang-base.
Preparing to unpack .../erlang-base_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-base (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-asn1.
Preparing to unpack .../erlang-asn1_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-asn1 (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-mnesia.
Preparing to unpack .../erlang-mnesia_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-mnesia (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-runtime-tools.
Preparing to unpack .../erlang-runtime-tools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-runtime-tools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-crypto.
Preparing to unpack .../erlang-crypto_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-crypto (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-public-key.
Preparing to unpack .../erlang-public-key_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-public-key (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-ssl.
Preparing to unpack .../erlang-ssl_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-ssl (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-inets.
Preparing to unpack .../erlang-inets_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-inets (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-corba.
Preparing to unpack .../erlang-corba_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-corba (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-syntax-tools.
Preparing to unpack .../erlang-syntax-tools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-syntax-tools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-diameter.
Preparing to unpack .../erlang-diameter_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-diameter (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-xmerl.
Preparing to unpack .../erlang-xmerl_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-xmerl (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-edoc.
Preparing to unpack .../erlang-edoc_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-edoc (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-eldap.
Preparing to unpack .../erlang-eldap_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-eldap (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-erl-docgen.
Preparing to unpack .../erlang-erl-docgen_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-erl-docgen (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-eunit.
Preparing to unpack .../erlang-eunit_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-eunit (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-ic.
Preparing to unpack .../erlang-ic_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-ic (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-odbc.
Preparing to unpack .../erlang-odbc_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-odbc (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-snmp.
Preparing to unpack .../erlang-snmp_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-snmp (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-os-mon.
Preparing to unpack .../erlang-os-mon_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-os-mon (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-parsetools.
Preparing to unpack .../erlang-parsetools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-parsetools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-percept.
Preparing to unpack .../erlang-percept_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-percept (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-ssh.
Preparing to unpack .../erlang-ssh_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-ssh (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-webtool.
Preparing to unpack .../erlang-webtool_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-webtool (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-tools.
Preparing to unpack .../erlang-tools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-tools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-nox.
Preparing to unpack .../erlang-nox_1%3a17.3-dfsg-3ubuntu1_all.deb ...
Unpacking erlang-nox (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package lksctp-tools.
Preparing to unpack .../lksctp-tools_1.0.16+dfsg-2_amd64.deb ...
Unpacking lksctp-tools (1.0.16+dfsg-2) ...
Selecting previously unselected package rabbitmq-server.
Preparing to unpack .../rabbitmq-server_3.5.4-1_all.deb ...
Unpacking rabbitmq-server (3.5.4-1) ...
Processing triggers for man-db (2.7.0.2-5) ...
Processing triggers for systemd (219-7ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Setting up libodbc1:amd64 (2.3.1-3) ...
Setting up libsctp1:amd64 (1.0.16+dfsg-2) ...
Setting up erlang-base (1:17.3-dfsg-3ubuntu1) ...
Searching for services which depend on erlang and should be started...none found.
Setting up erlang-asn1 (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-mnesia (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-runtime-tools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-crypto (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-public-key (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-ssl (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-inets (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-corba (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-syntax-tools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-diameter (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-xmerl (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-edoc (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-eldap (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-erl-docgen (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-eunit (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-ic (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-odbc (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-snmp (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-os-mon (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-parsetools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-percept (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-ssh (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-webtool (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-tools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-nox (1:17.3-dfsg-3ubuntu1) ...
Setting up lksctp-tools (1.0.16+dfsg-2) ...
Setting up rabbitmq-server (3.5.4-1) ...
Adding group `rabbitmq' (GID 144) ...
Done.
Adding system user `rabbitmq' (UID 131) ...
Adding new user `rabbitmq' (UID 131) with group `rabbitmq' ...
Not creating home directory `/var/lib/rabbitmq'.
Job for rabbitmq-server.service failed. See "systemctl status rabbitmq-server.service" and "journalctl -xe" for details.
invoke-rc.d: initscript rabbitmq-server, action "start" failed.
dpkg: error processing package rabbitmq-server (--configure):
 subprocess installed post-installation script returned error exit status 1
Processing triggers for libc-bin (2.21-0ubuntu4) ...
Processing triggers for systemd (219-7ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Errors were encountered while processing:
 rabbitmq-server
E: Sub-process /usr/bin/dpkg returned an error code (1)
Error: /Stage[main]/Rabbitmq::Install/Package[rabbitmq-server]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install rabbitmq-server' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
The following packages were automatically installed and are no longer required:
  linux-headers-3.19.0-15 linux-headers-3.19.0-15-generic
  linux-image-3.19.0-15-generic linux-image-extra-3.19.0-15-generic
Use 'apt-get autoremove' to remove them.
The following extra packages will be installed:
  erlang-asn1 erlang-base erlang-corba erlang-crypto erlang-diameter
  erlang-edoc erlang-eldap erlang-erl-docgen erlang-eunit erlang-ic
  erlang-inets erlang-mnesia erlang-nox erlang-odbc erlang-os-mon
  erlang-parsetools erlang-percept erlang-public-key erlang-runtime-tools
  erlang-snmp erlang-ssh erlang-ssl erlang-syntax-tools erlang-tools
  erlang-webtool erlang-xmerl libodbc1 libsctp1 lksctp-tools
Suggested packages:
  erlang erlang-manpages erlang-doc xsltproc fop erlang-ic-java
  erlang-observer libmyodbc odbc-postgresql tdsodbc unixodbc-bin
The following NEW packages will be installed:
  erlang-asn1 erlang-base erlang-corba erlang-crypto erlang-diameter
  erlang-edoc erlang-eldap erlang-erl-docgen erlang-eunit erlang-ic
  erlang-inets erlang-mnesia erlang-nox erlang-odbc erlang-os-mon
  erlang-parsetools erlang-percept erlang-public-key erlang-runtime-tools
  erlang-snmp erlang-ssh erlang-ssl erlang-syntax-tools erlang-tools
  erlang-webtool erlang-xmerl libodbc1 libsctp1 lksctp-tools rabbitmq-server
0 upgraded, 30 newly installed, 0 to remove and 0 not upgraded.
Need to get 23.2 MB of archives.
After this operation, 41.1 MB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu/ vivid/main libodbc1 amd64 2.3.1-3 [176 kB]
Get:2 http://www.rabbitmq.com/debian/ testing/main rabbitmq-server all 3.5.4-1 [4177 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu/ vivid/main libsctp1 amd64 1.0.16+dfsg-2 [8414 B]
Get:4 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-base amd64 1:17.3-dfsg-3ubuntu1 [6776 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-asn1 amd64 1:17.3-dfsg-3ubuntu1 [756 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-mnesia amd64 1:17.3-dfsg-3ubuntu1 [661 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-runtime-tools amd64 1:17.3-dfsg-3ubuntu1 [167 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-crypto amd64 1:17.3-dfsg-3ubuntu1 [108 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-public-key amd64 1:17.3-dfsg-3ubuntu1 [513 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-ssl amd64 1:17.3-dfsg-3ubuntu1 [582 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-inets amd64 1:17.3-dfsg-3ubuntu1 [743 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-corba amd64 1:17.3-dfsg-3ubuntu1 [2233 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-syntax-tools amd64 1:17.3-dfsg-3ubuntu1 [296 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-diameter amd64 1:17.3-dfsg-3ubuntu1 [619 kB]
Get:15 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-xmerl amd64 1:17.3-dfsg-3ubuntu1 [968 kB]
Get:16 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-edoc amd64 1:17.3-dfsg-3ubuntu1 [305 kB]
Get:17 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-eldap amd64 1:17.3-dfsg-3ubuntu1 [93.8 kB]
Get:18 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-erl-docgen amd64 1:17.3-dfsg-3ubuntu1 [135 kB]
Get:19 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-eunit amd64 1:17.3-dfsg-3ubuntu1 [137 kB]
Get:20 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-ic amd64 1:17.3-dfsg-3ubuntu1 [819 kB]
Get:21 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-odbc amd64 1:17.3-dfsg-3ubuntu1 [50.7 kB]
Get:22 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-snmp amd64 1:17.3-dfsg-3ubuntu1 [1528 kB]
Get:23 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-os-mon amd64 1:17.3-dfsg-3ubuntu1 [95.4 kB]
Get:24 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-parsetools amd64 1:17.3-dfsg-3ubuntu1 [156 kB]
Get:25 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-percept amd64 1:17.3-dfsg-3ubuntu1 [136 kB]
Get:26 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-ssh amd64 1:17.3-dfsg-3ubuntu1 [364 kB]
Get:27 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-webtool amd64 1:17.3-dfsg-3ubuntu1 [39.7 kB]
Get:28 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-tools amd64 1:17.3-dfsg-3ubuntu1 [507 kB]
Get:29 http://us.archive.ubuntu.com/ubuntu/ vivid/main erlang-nox all 1:17.3-dfsg-3ubuntu1 [18.1 kB]
Get:30 http://us.archive.ubuntu.com/ubuntu/ vivid/main lksctp-tools amd64 1.0.16+dfsg-2 [41.9 kB]
Fetched 23.2 MB in 3min 14s (119 kB/s)
Selecting previously unselected package libodbc1:amd64.
(Reading database ... 253732 files and directories currently installed.)
Preparing to unpack .../libodbc1_2.3.1-3_amd64.deb ...
Unpacking libodbc1:amd64 (2.3.1-3) ...
Selecting previously unselected package libsctp1:amd64.
Preparing to unpack .../libsctp1_1.0.16+dfsg-2_amd64.deb ...
Unpacking libsctp1:amd64 (1.0.16+dfsg-2) ...
Selecting previously unselected package erlang-base.
Preparing to unpack .../erlang-base_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-base (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-asn1.
Preparing to unpack .../erlang-asn1_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-asn1 (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-mnesia.
Preparing to unpack .../erlang-mnesia_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-mnesia (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-runtime-tools.
Preparing to unpack .../erlang-runtime-tools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-runtime-tools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-crypto.
Preparing to unpack .../erlang-crypto_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-crypto (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-public-key.
Preparing to unpack .../erlang-public-key_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-public-key (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-ssl.
Preparing to unpack .../erlang-ssl_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-ssl (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-inets.
Preparing to unpack .../erlang-inets_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-inets (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-corba.
Preparing to unpack .../erlang-corba_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-corba (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-syntax-tools.
Preparing to unpack .../erlang-syntax-tools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-syntax-tools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-diameter.
Preparing to unpack .../erlang-diameter_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-diameter (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-xmerl.
Preparing to unpack .../erlang-xmerl_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-xmerl (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-edoc.
Preparing to unpack .../erlang-edoc_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-edoc (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-eldap.
Preparing to unpack .../erlang-eldap_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-eldap (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-erl-docgen.
Preparing to unpack .../erlang-erl-docgen_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-erl-docgen (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-eunit.
Preparing to unpack .../erlang-eunit_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-eunit (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-ic.
Preparing to unpack .../erlang-ic_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-ic (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-odbc.
Preparing to unpack .../erlang-odbc_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-odbc (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-snmp.
Preparing to unpack .../erlang-snmp_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-snmp (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-os-mon.
Preparing to unpack .../erlang-os-mon_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-os-mon (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-parsetools.
Preparing to unpack .../erlang-parsetools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-parsetools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-percept.
Preparing to unpack .../erlang-percept_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-percept (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-ssh.
Preparing to unpack .../erlang-ssh_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-ssh (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-webtool.
Preparing to unpack .../erlang-webtool_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-webtool (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-tools.
Preparing to unpack .../erlang-tools_1%3a17.3-dfsg-3ubuntu1_amd64.deb ...
Unpacking erlang-tools (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package erlang-nox.
Preparing to unpack .../erlang-nox_1%3a17.3-dfsg-3ubuntu1_all.deb ...
Unpacking erlang-nox (1:17.3-dfsg-3ubuntu1) ...
Selecting previously unselected package lksctp-tools.
Preparing to unpack .../lksctp-tools_1.0.16+dfsg-2_amd64.deb ...
Unpacking lksctp-tools (1.0.16+dfsg-2) ...
Selecting previously unselected package rabbitmq-server.
Preparing to unpack .../rabbitmq-server_3.5.4-1_all.deb ...
Unpacking rabbitmq-server (3.5.4-1) ...
Processing triggers for man-db (2.7.0.2-5) ...
Processing triggers for systemd (219-7ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Setting up libodbc1:amd64 (2.3.1-3) ...
Setting up libsctp1:amd64 (1.0.16+dfsg-2) ...
Setting up erlang-base (1:17.3-dfsg-3ubuntu1) ...
Searching for services which depend on erlang and should be started...none found.
Setting up erlang-asn1 (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-mnesia (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-runtime-tools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-crypto (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-public-key (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-ssl (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-inets (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-corba (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-syntax-tools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-diameter (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-xmerl (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-edoc (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-eldap (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-erl-docgen (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-eunit (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-ic (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-odbc (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-snmp (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-os-mon (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-parsetools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-percept (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-ssh (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-webtool (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-tools (1:17.3-dfsg-3ubuntu1) ...
Setting up erlang-nox (1:17.3-dfsg-3ubuntu1) ...
Setting up lksctp-tools (1.0.16+dfsg-2) ...
Setting up rabbitmq-server (3.5.4-1) ...
Adding group `rabbitmq' (GID 144) ...
Done.
Adding system user `rabbitmq' (UID 131) ...
Adding new user `rabbitmq' (UID 131) with group `rabbitmq' ...
Not creating home directory `/var/lib/rabbitmq'.
Job for rabbitmq-server.service failed. See "systemctl status rabbitmq-server.service" and "journalctl -xe" for details.
invoke-rc.d: initscript rabbitmq-server, action "start" failed.
dpkg: error processing package rabbitmq-server (--configure):
 subprocess installed post-installation script returned error exit status 1
Processing triggers for libc-bin (2.21-0ubuntu4) ...
Processing triggers for systemd (219-7ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Errors were encountered while processing:
 rabbitmq-server
E: Sub-process /usr/bin/dpkg returned an error code (1)
Notice: /Stage[main]/Rabbitmq/Rabbitmq_plugin[rabbitmq_management]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq/Rabbitmq_plugin[rabbitmq_management]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Config/File[/etc/rabbitmq]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Config/File[/etc/rabbitmq]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Config/File[rabbitmq.config]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Config/File[rabbitmq.config]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Config/File[/etc/default/rabbitmq-server]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Config/File[/etc/default/rabbitmq-server]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Config/File[rabbitmqadmin.conf]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Config/File[rabbitmqadmin.conf]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Scheduler/Nova_config[DEFAULT/scheduler_driver]/ensure: created
Info: /Stage[main]/Nova::Scheduler/Nova_config[DEFAULT/scheduler_driver]: Scheduling refresh of Exec[post-nova_config]
Info: /Stage[main]/Nova::Scheduler/Nova_config[DEFAULT/scheduler_driver]: Scheduling refresh of Service[nova-scheduler]
Notice: /Stage[main]/Neutron::Agents::L3/Package[neutron-l3]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/agent_mode]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/agent_mode]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/periodic_fuzzy_delay]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/periodic_fuzzy_delay]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/use_namespaces]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/use_namespaces]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/enable_metadata_proxy]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/enable_metadata_proxy]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/router_delete_namespaces]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/router_delete_namespaces]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/handle_internal_only_routers]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/handle_internal_only_routers]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/interface_driver]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/interface_driver]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Cinder::Volume/Package[cinder-volume]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/internal_service_availability_zone]/ensure: created
Info: /Stage[main]/Nova::Compute/Nova_config[DEFAULT/internal_service_availability_zone]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/measure_interval]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/measure_interval]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/nova_metadata_port]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/nova_metadata_port]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/vif_plugging_is_fatal]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/vif_plugging_is_fatal]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/virt_type]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/virt_type]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_use_ssl]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/libvirt/libvirtd.conf auth_tcp]/ensure: created
Info: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/libvirt/libvirtd.conf auth_tcp]: Scheduling refresh of Service[libvirt]
Notice: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/default/libvirt-bin libvirtd opts]/ensure: created
Info: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/default/libvirt-bin libvirtd opts]: Scheduling refresh of Service[libvirt]
Notice: /Stage[main]/Nova::Vncproxy::Common/Nova_config[DEFAULT/novncproxy_base_url]/ensure: created
Info: /Stage[main]/Nova::Vncproxy::Common/Nova_config[DEFAULT/novncproxy_base_url]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/auth_strategy]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/auth_strategy]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/default_tenant_id]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/default_tenant_id]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/url]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/url]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/send_arp_for_ha]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/send_arp_for_ha]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Openstacklib::Openstackclient/Package[python-openstackclient]/ensure: ensure changed 'purged' to 'latest'
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/service_down_time]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/service_down_time]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Mysql::Server::Config/File[mysql-config-file]/ensure: defined content as '{md5}8409e6c8beee8ce9549cf3f3a82cc764'
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[DEFAULT/vncserver_listen]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[DEFAULT/vncserver_listen]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/nova_metadata_protocol]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/nova_metadata_protocol]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Glance::Registry/Package[glance-registry]/ensure: ensure changed 'purged' to 'present'
Info: /Package[glance-registry]: Scheduling refresh of Exec[glance-manage db_sync]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_host]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_host]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_host]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/log_dir]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/log_dir]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/log_dir]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_password]/value: value changed '[old secret redacted]' to '[new secret redacted]'
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_password]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/use_syslog]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/use_syslog]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/use_syslog]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_port]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_port]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_port]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[database/idle_timeout]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[database/idle_timeout]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[database/idle_timeout]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[database/connection]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[database/connection]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[database/connection]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[paste_deploy/flavor]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[paste_deploy/flavor]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[paste_deploy/flavor]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_protocol]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_protocol]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_protocol]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Neutron::Server/Package[neutron-server]/ensure: ensure changed 'purged' to 'present'
Info: /Package[neutron-server]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/identity_uri]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/identity_uri]: Scheduling refresh of Service[neutron-server]
Notice: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/admin_user]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/admin_user]: Scheduling refresh of Service[neutron-server]
Notice: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/admin_password]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/admin_password]: Scheduling refresh of Service[neutron-server]
Notice: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/auth_uri]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/auth_uri]: Scheduling refresh of Service[neutron-server]
Notice: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/libvirt/libvirtd.conf listen_tls]/ensure: created
Info: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/libvirt/libvirtd.conf listen_tls]: Scheduling refresh of Service[libvirt]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/ovs_bridge]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/ovs_bridge]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/notification_topics]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/notification_topics]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_uri]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_uri]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/periodic_interval]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/periodic_interval]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Neutron::Agents::Lbaas/Package[neutron-lbaas-agent]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/use_namespaces]/ensure: created
Info: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/use_namespaces]: Scheduling refresh of Service[neutron-lbaas-service]
Notice: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[haproxy/user_group]/ensure: created
Info: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[haproxy/user_group]: Scheduling refresh of Service[neutron-lbaas-service]
Notice: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-lbaas-service]
Notice: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/interface_driver]/ensure: created
Info: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/interface_driver]: Scheduling refresh of Service[neutron-lbaas-service]
Notice: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/device_driver]/ensure: created
Info: /Stage[main]/Neutron::Agents::Lbaas/Neutron_lbaas_agent_config[DEFAULT/device_driver]: Scheduling refresh of Service[neutron-lbaas-service]
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/inject_key]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[libvirt/inject_key]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Objectstore/Nova::Generic_service[objectstore]/Package[nova-objectstore]/ensure: ensure changed 'purged' to 'present'
Info: /Package[nova-objectstore]: Scheduling refresh of Service[nova-objectstore]
Notice: /Stage[main]/Nova::Api/Nova_config[neutron/service_metadata_proxy]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[neutron/service_metadata_proxy]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/osapi_compute_listen]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/osapi_compute_listen]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[osapi_v3/enabled]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[osapi_v3/enabled]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/ec2_listen]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/ec2_listen]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/admin_password]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/admin_password]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/admin_user]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/admin_user]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/volume_api_class]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/volume_api_class]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/ec2_workers]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/ec2_workers]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/admin_tenant_name]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/use_forwarded_for]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/use_forwarded_for]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/osapi_volume_listen]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/osapi_volume_listen]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/metadata_listen]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/metadata_listen]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Package[dnsmasq-utils]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron::Agents::Dhcp/Package[neutron-dhcp-agent]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_ssl]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]/value: value changed '%SERVICE_USER%' to 'neutron'
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/kombu_reconnect_delay]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/use_namespaces]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/use_namespaces]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_scheduler_driver]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/resync_interval]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/resync_interval]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/use_syslog]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agent_notification]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/log_dir]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]/value: value changed '%SERVICE_TENANT_NAME%' to 'services'
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[agent/root_helper]/value: value changed 'sudo /usr/bin/neutron-rootwrap /etc/neutron/rootwrap.conf' to 'sudo neutron-rootwrap /etc/neutron/rootwrap.conf'
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[agent/root_helper]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/min_pool_size]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/rpc_backend]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]/value: value changed 'http://127.0.0.1:5000' to 'http://192.168.247.121:35357'
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/service_plugins]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/enable_metadata_network]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/enable_metadata_network]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/control_exchange]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/allow_automatic_l3agent_failover]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/dhcp_delete_namespaces]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/dhcp_delete_namespaces]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]/value: value changed '[old secret redacted]' to '[new secret redacted]'
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/admin_password]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/enable_isolated_metadata]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/enable_isolated_metadata]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/connection]/value: value changed '[old secret redacted]' to '[new secret redacted]'
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/connection]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_pool_size]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/rpc_workers]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron/Neutron_config[agent/report_interval]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[agent/report_interval]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/auth_strategy]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]/value: value changed 'http://127.0.0.1:35357/v2.0/' to 'http://192.168.247.121:5000/v2.0'
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[keystone_authtoken/auth_uri]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_overlapping_ips]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/dhcp_domain]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/dhcp_domain]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/api_workers]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_virtual_host]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/agent_down_time]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/debug]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_use_ssl]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/verbose]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_host]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/root_helper]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/root_helper]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_sorting]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/interface_driver]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/interface_driver]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/mac_generation_retries]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_password]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_ha_queues]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_agents_per_network]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/lock_path]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_overflow]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/dhcp_driver]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/dhcp_driver]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_bulk]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/bind_port]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/max_retries]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/router_distributed]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/retry_interval]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_host]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/state_path]/ensure: created
Info: /Stage[main]/Neutron::Agents::Dhcp/Neutron_dhcp_agent_config[DEFAULT/state_path]: Scheduling refresh of Service[neutron-dhcp-service]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/auth_strategy]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/auth_strategy]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/allow_pagination]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/region_name]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[neutron/region_name]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/dhcp_lease_duration]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/identity_uri]/ensure: removed
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/identity_uri]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/identity_uri]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/cache_url]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/cache_url]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/debug]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/debug]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/debug]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Main/Package[apache2]/ensure: ensure changed 'purged' to 'latest'
Notice: /Stage[main]/Nova::Compute::Libvirt/Nova_config[DEFAULT/compute_driver]/ensure: created
Info: /Stage[main]/Nova::Compute::Libvirt/Nova_config[DEFAULT/compute_driver]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/osapi_compute_workers]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/osapi_compute_workers]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[securitygroup/enable_security_group]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[securitygroup/enable_security_group]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[securitygroup/enable_security_group]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vxlan]/Neutron_plugin_ml2[ml2_type_vxlan/vni_ranges]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vxlan]/Neutron_plugin_ml2[ml2_type_vxlan/vni_ranges]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vxlan]/Neutron_plugin_ml2[ml2_type_vxlan/vni_ranges]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/type_drivers]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/type_drivers]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/type_drivers]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/tenant_network_types]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/tenant_network_types]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/tenant_network_types]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/mechanism_drivers]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/mechanism_drivers]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron_plugin_ml2[ml2/mechanism_drivers]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[gre]/Neutron_plugin_ml2[ml2_type_gre/tunnel_id_ranges]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[gre]/Neutron_plugin_ml2[ml2_type_gre/tunnel_id_ranges]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[gre]/Neutron_plugin_ml2[ml2_type_gre/tunnel_id_ranges]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Plugins::Ml2/File[/etc/neutron/plugin.ini]/ensure: created
Notice: /Stage[main]/Neutron::Plugins::Ml2/File_line[/etc/default/neutron-server:NEUTRON_PLUGIN_CONFIG]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/File_line[/etc/default/neutron-server:NEUTRON_PLUGIN_CONFIG]: Scheduling refresh of Service[neutron-server]
Notice: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/identity_uri]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/identity_uri]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/external_network_bridge]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/external_network_bridge]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/rootwrap_config]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/rootwrap_config]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_hosts]/ensure: created
Info: /Stage[main]/Nova/Nova_config[oslo_messaging_rabbit/rabbit_hosts]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/rpc_backend]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/rpc_backend]: Scheduling refresh of Exec[post-nova_config]
Notice: /Package[neutron-vpnaas-agent]: Dependency Package[openswan] has failures: true
Warning: /Package[neutron-vpnaas-agent]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[DEFAULT/external_network_bridge]: Dependency Package[openswan] has failures: true
Warning: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[DEFAULT/external_network_bridge]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/vif_plugging_timeout]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/vif_plugging_timeout]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Conductor/Nova::Generic_service[conductor]/Package[nova-conductor]/ensure: ensure changed 'purged' to 'present'
Info: /Package[nova-conductor]: Scheduling refresh of Service[nova-conductor]
Notice: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/metadata_port]/ensure: created
Info: /Stage[main]/Neutron::Agents::L3/Neutron_l3_agent_config[DEFAULT/metadata_port]: Scheduling refresh of Service[neutron-l3]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/verbose]/ensure: created
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/verbose]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[DEFAULT/verbose]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Nova::Vncproxy/Package[python-numpy]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Nova::Vncproxy/Nova::Generic_service[vncproxy]/Package[nova-vncproxy]/ensure: ensure changed 'purged' to 'present'
Info: /Package[nova-vncproxy]: Scheduling refresh of Service[nova-vncproxy]
Notice: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/libvirt/libvirtd.conf listen_tcp]/ensure: created
Info: /Stage[main]/Nova::Migration::Libvirt/File_line[/etc/libvirt/libvirtd.conf listen_tcp]: Scheduling refresh of Service[libvirt]
Error: /Stage[main]/Nova::Compute::Libvirt/Service[libvirt]: Could not evaluate: Execution of '/sbin/status libvirt-bin' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Compute::Libvirt/Service[libvirt]: Failed to call refresh: Execution of '/sbin/status libvirt-bin' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Compute::Libvirt/Service[libvirt]: Execution of '/sbin/status libvirt-bin' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/interface_driver]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metering/Neutron_metering_agent_config[DEFAULT/interface_driver]: Scheduling refresh of Service[neutron-metering-service]
Info: Computing checksum on file /etc/memcached.conf
Info: /Stage[main]/Memcached/File[/etc/memcached.conf]: Filebucketed /etc/memcached.conf to puppet with sum 58c9e04b29e08c2e9b3094794d3ebd0e
Notice: /Stage[main]/Memcached/File[/etc/memcached.conf]/content: content changed '{md5}58c9e04b29e08c2e9b3094794d3ebd0e' to '{md5}b30fd2834c3de83064204a8df72db6c7'
Info: /Stage[main]/Memcached/File[/etc/memcached.conf]: Scheduling refresh of Service[memcached]
Notice: /Stage[main]/Memcached/Service[memcached]: Triggered 'refresh' from 1 events
Notice: /Stage[main]/Main/Package[openstack-dashboard]/ensure: ensure changed 'purged' to 'latest'
Notice: /Stage[main]/Main/File_line[dashboard_openstack_host]/ensure: created
Notice: /Stage[main]/Main/File_line[dashboard_default_role]/ensure: created
Notice: /Stage[main]/Main/Exec[get-openstack-dashboard-theme]/returns: executed successfully
Notice: /Stage[main]/Main/Package[openstack-dashboard-ubuntu-theme]/ensure: removed
Error: Could not update: Execution of '/usr/bin/dpkg --force-confold -i /tmp/openstack-dashboard-cloudbase-theme.deb' returned 1: Selecting previously unselected package openstack-dashboard-cloudbase-theme.
(Reading database ... 273812 files and directories currently installed.)
Preparing to unpack .../openstack-dashboard-cloudbase-theme.deb ...
Unpacking openstack-dashboard-cloudbase-theme (1:2015.1.0-0ubuntu1~cloud0) ...
dpkg: dependency problems prevent configuration of openstack-dashboard-cloudbase-theme:
 openstack-dashboard-cloudbase-theme depends on openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0); however:
  Version of openstack-dashboard on system is 1:2015.1.1-0ubuntu1.

dpkg: error processing package openstack-dashboard-cloudbase-theme (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 openstack-dashboard-cloudbase-theme
Wrapped exception:
Execution of '/usr/bin/dpkg --force-confold -i /tmp/openstack-dashboard-cloudbase-theme.deb' returned 1: Selecting previously unselected package openstack-dashboard-cloudbase-theme.
(Reading database ... 273812 files and directories currently installed.)
Preparing to unpack .../openstack-dashboard-cloudbase-theme.deb ...
Unpacking openstack-dashboard-cloudbase-theme (1:2015.1.0-0ubuntu1~cloud0) ...
dpkg: dependency problems prevent configuration of openstack-dashboard-cloudbase-theme:
 openstack-dashboard-cloudbase-theme depends on openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0); however:
  Version of openstack-dashboard on system is 1:2015.1.1-0ubuntu1.

dpkg: error processing package openstack-dashboard-cloudbase-theme (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 openstack-dashboard-cloudbase-theme
Error: /Stage[main]/Main/Package[openstack-dashboard-cloudbase-theme]/ensure: change from purged to latest failed: Could not update: Execution of '/usr/bin/dpkg --force-confold -i /tmp/openstack-dashboard-cloudbase-theme.deb' returned 1: Selecting previously unselected package openstack-dashboard-cloudbase-theme.
(Reading database ... 273812 files and directories currently installed.)
Preparing to unpack .../openstack-dashboard-cloudbase-theme.deb ...
Unpacking openstack-dashboard-cloudbase-theme (1:2015.1.0-0ubuntu1~cloud0) ...
dpkg: dependency problems prevent configuration of openstack-dashboard-cloudbase-theme:
 openstack-dashboard-cloudbase-theme depends on openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0); however:
  Version of openstack-dashboard on system is 1:2015.1.1-0ubuntu1.

dpkg: error processing package openstack-dashboard-cloudbase-theme (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 openstack-dashboard-cloudbase-theme
Notice: /Stage[main]/Main/Service[apache2]: Dependency Package[openstack-dashboard-cloudbase-theme] has failures: true
Warning: /Stage[main]/Main/Service[apache2]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova/Nova_config[DEFAULT/use_syslog]/ensure: created
Info: /Stage[main]/Nova/Nova_config[DEFAULT/use_syslog]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[DEFAULT/base_mac]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Nova::Api/Nova_config[DEFAULT/metadata_workers]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[DEFAULT/metadata_workers]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/dhcp_domain]/ensure: created
Info: /Stage[main]/Nova::Network::Neutron/Nova_config[DEFAULT/dhcp_domain]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Rabbitmq::Config/File[/etc/rabbitmq/ssl]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Config/File[/etc/rabbitmq/ssl]: Skipping because of failed dependencies
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install glance-api' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Error: /Stage[main]/Glance::Api/Package[glance-api]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install glance-api' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Notice: /Stage[main]/Glance::Api/Glance_api_config[database/idle_timeout]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[database/idle_timeout]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/registry_port]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/registry_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_userid]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_userid]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[glance_store/os_region_name]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[glance_store/os_region_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_ca_certs]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_ca_certs]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/log_dir]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/log_dir]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/show_image_direct_url]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/show_image_direct_url]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/registry_port]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/registry_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/debug]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/debug]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/admin_user]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/admin_user]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/image_cache_dir]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/image_cache_dir]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/bind_host]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/bind_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_use_ssl]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_use_ssl]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Backend::File/Glance_api_config[glance_store/default_store]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Backend::File/Glance_api_config[glance_store/default_store]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Backend::File/Glance_api_config[glance_store/filesystem_store_datadir]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Backend::File/Glance_api_config[glance_store/filesystem_store_datadir]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/key_file]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/key_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_ha_queues]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_ha_queues]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_port]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/identity_uri]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/identity_uri]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[paste_deploy/flavor]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[paste_deploy/flavor]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_host]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_keyfile]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_keyfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_virtual_host]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_virtual_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/verbose]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/verbose]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_version]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_version]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_notification_exchange]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_notification_exchange]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/admin_password]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/admin_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[glance_store/os_region_name]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[glance_store/os_region_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/admin_tenant_name]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/admin_tenant_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/admin_tenant_name]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/admin_tenant_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[database/connection]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[database/connection]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_admin_prefix]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_admin_prefix]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/backlog]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/backlog]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_certfile]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/kombu_ssl_certfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/log_file]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/log_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_protocol]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_protocol]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Backend::File/Glance_cache_config[glance_store/filesystem_store_datadir]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Backend::File/Glance_cache_config[glance_store/filesystem_store_datadir]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/registry_client_protocol]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/registry_client_protocol]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/cert_file]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/cert_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/workers]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/workers]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_password]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/admin_password]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/admin_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/use_syslog]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/use_syslog]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/registry_host]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/registry_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/bind_port]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/bind_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_hosts]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_hosts]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_uri]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/auth_uri]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance/File[/etc/glance/]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance/File[/etc/glance/]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/File[/etc/glance/glance-cache.conf]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/File[/etc/glance/glance-cache.conf]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/File[/etc/glance/glance-api-paste.ini]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/File[/etc/glance/glance-api-paste.ini]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/File[/etc/glance/glance-api.conf]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/File[/etc/glance/glance-api.conf]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Registry/File[/etc/glance/glance-registry.conf]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Registry/File[/etc/glance/glance-registry.conf]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/ca_file]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/ca_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/admin_user]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[keystone_authtoken/admin_user]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Registry/File[/etc/glance/glance-registry-paste.ini]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Registry/File[/etc/glance/glance-registry-paste.ini]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[DEFAULT/amqp_durable_queues]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[DEFAULT/amqp_durable_queues]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_notification_topic]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[oslo_messaging_rabbit/rabbit_notification_topic]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/registry_host]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/registry_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[glance_store/stores]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[glance_store/stores]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/debug]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/debug]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/verbose]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_api_config[DEFAULT/verbose]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[DEFAULT/notification_driver]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Notify::Rabbitmq/Glance_api_config[DEFAULT/notification_driver]: Skipping because of failed dependencies
Info: Class[Mysql::Server::Config]: Scheduling refresh of Class[Mysql::Server::Service]
Info: Class[Mysql::Server::Service]: Scheduling refresh of Service[mysqld]
Error: /Stage[main]/Mysql::Server::Service/Service[mysqld]: Could not evaluate: Execution of '/sbin/status mysql' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Mysql::Server::Service/Service[mysqld]: Failed to call refresh: Execution of '/sbin/status mysql' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Mysql::Server::Service/Service[mysqld]: Execution of '/sbin/status mysql' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Mysql::Server::Service/File[/var/log/mysql/error.log]/group: group changed 'adm' to 'mysql'
Notice: /Stage[main]/Mysql::Server::Root_password/Mysql_user[root@localhost]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Mysql::Server::Root_password/Mysql_user[root@localhost]: Skipping because of failed dependencies
Notice: /Stage[main]/Mysql::Server::Root_password/File[/root/.my.cnf]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Mysql::Server::Root_password/File[/root/.my.cnf]: Skipping because of failed dependencies
Notice: /Stage[main]/Mysql::Server/Anchor[mysql::server::end]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Mysql::Server/Anchor[mysql::server::end]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Mysql_database[neutron]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Mysql_database[neutron]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Mysql_database[nova]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Mysql_database[nova]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_127.0.0.1]/Mysql_user[neutron@127.0.0.1]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_127.0.0.1]/Mysql_user[neutron@127.0.0.1]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Mysql_database[glance]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Mysql_database[glance]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_%]/Mysql_user[glance@%]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_%]/Mysql_user[glance@%]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_%]/Mysql_user[nova@%]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_%]/Mysql_user[nova@%]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_%]/Mysql_grant[nova@%/nova.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_%]/Mysql_grant[nova@%/nova.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_%]/Mysql_grant[glance@%/glance.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_%]/Mysql_grant[glance@%/glance.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Mysql_database[cinder]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Mysql_database[cinder]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_127.0.0.1]/Mysql_user[nova@127.0.0.1]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_127.0.0.1]/Mysql_user[nova@127.0.0.1]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Mysql_database[keystone]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Mysql_database[keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_%]/Mysql_user[keystone@%]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_%]/Mysql_user[keystone@%]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_%]/Mysql_grant[keystone@%/keystone.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_%]/Mysql_grant[keystone@%/keystone.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_127.0.0.1]/Mysql_user[keystone@127.0.0.1]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_127.0.0.1]/Mysql_user[keystone@127.0.0.1]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_%]/Mysql_user[cinder@%]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_%]/Mysql_user[cinder@%]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_127.0.0.1]/Mysql_grant[keystone@127.0.0.1/keystone.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Db::Mysql/Openstacklib::Db::Mysql[keystone]/Openstacklib::Db::Mysql::Host_access[keystone_127.0.0.1]/Mysql_grant[keystone@127.0.0.1/keystone.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_127.0.0.1]/Mysql_user[glance@127.0.0.1]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_127.0.0.1]/Mysql_user[glance@127.0.0.1]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_127.0.0.1]/Mysql_grant[glance@127.0.0.1/glance.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Db::Mysql/Openstacklib::Db::Mysql[glance]/Openstacklib::Db::Mysql::Host_access[glance_127.0.0.1]/Mysql_grant[glance@127.0.0.1/glance.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_%]/Mysql_user[neutron@%]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_%]/Mysql_user[neutron@%]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_127.0.0.1]/Mysql_grant[neutron@127.0.0.1/neutron.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_127.0.0.1]/Mysql_grant[neutron@127.0.0.1/neutron.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_127.0.0.1]/Mysql_grant[nova@127.0.0.1/nova.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Db::Mysql/Openstacklib::Db::Mysql[nova]/Openstacklib::Db::Mysql::Host_access[nova_127.0.0.1]/Mysql_grant[nova@127.0.0.1/nova.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_127.0.0.1]/Mysql_user[cinder@127.0.0.1]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_127.0.0.1]/Mysql_user[cinder@127.0.0.1]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_127.0.0.1]/Mysql_grant[cinder@127.0.0.1/cinder.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_127.0.0.1]/Mysql_grant[cinder@127.0.0.1/cinder.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_%]/Mysql_grant[neutron@%/neutron.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Db::Mysql/Openstacklib::Db::Mysql[neutron]/Openstacklib::Db::Mysql::Host_access[neutron_%]/Mysql_grant[neutron@%/neutron.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_%]/Mysql_grant[cinder@%/cinder.*]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Db::Mysql/Openstacklib::Db::Mysql[cinder]/Openstacklib::Db::Mysql::Host_access[cinder_%]/Mysql_grant[cinder@%/cinder.*]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/metadata_proxy_shared_secret]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/metadata_proxy_shared_secret]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vxlan]/Neutron_plugin_ml2[ml2_type_vxlan/vxlan_group]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vxlan]/Neutron_plugin_ml2[ml2_type_vxlan/vxlan_group]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vxlan]/Neutron_plugin_ml2[ml2_type_vxlan/vxlan_group]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/auth_uri]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[keystone_authtoken/auth_uri]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_tenant_name]/value: value changed '%SERVICE_TENANT_NAME%' to 'services'
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_tenant_name]: Scheduling refresh of Service[glance-registry]
Notice: /Stage[main]/Nova::Api/Nova_config[neutron/metadata_proxy_shared_secret]/ensure: created
Info: /Stage[main]/Nova::Api/Nova_config[neutron/metadata_proxy_shared_secret]: Scheduling refresh of Exec[post-nova_config]
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vlan]/Neutron_plugin_ml2[ml2_type_vlan/network_vlan_ranges]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vlan]/Neutron_plugin_ml2[ml2_type_vlan/network_vlan_ranges]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[vlan]/Neutron_plugin_ml2[ml2_type_vlan/network_vlan_ranges]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[DEFAULT/interface_driver]: Dependency Package[openswan] has failures: true
Warning: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[DEFAULT/interface_driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[vpnagent/vpn_device_driver]: Dependency Package[openswan] has failures: true
Warning: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[vpnagent/vpn_device_driver]: Skipping because of failed dependencies
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install cinder-scheduler' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Error: /Stage[main]/Cinder::Scheduler/Package[cinder-scheduler]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install cinder-scheduler' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/admin_tenant_name]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/admin_tenant_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_ha_queues]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_ha_queues]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volume_group]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volume_group]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/enable_v2_api]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/enable_v2_api]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/iscsi_protocol]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/iscsi_protocol]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/idle_timeout]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/idle_timeout]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/use_syslog]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/use_syslog]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/api_paste_config]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/api_paste_config]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/ssl_key_file]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/ssl_key_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/default_volume_type]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/default_volume_type]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volume_driver]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volume_driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_host]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/iscsi_helper]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/iscsi_helper]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/debug]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/debug]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_host]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/storage_availability_zone]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/storage_availability_zone]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/max_pool_size]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/max_pool_size]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/ssl_cert_file]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/ssl_cert_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_version]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_version]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_use_ssl]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_use_ssl]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_keyfile]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_keyfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/log_dir]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/log_dir]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/auth_strategy]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/auth_strategy]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/osapi_volume_listen]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/osapi_volume_listen]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/osapi_volume_workers]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_config[DEFAULT/osapi_volume_workers]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/service_port]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/service_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/iscsi_ip_address]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/iscsi_ip_address]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/max_retries]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/max_retries]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_ca_certs]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_ca_certs]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_uri]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_uri]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/retry_interval]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/retry_interval]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volume_backend_name]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volume_backend_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_hosts]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_hosts]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_port]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/service_host]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/service_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_admin_prefix]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_admin_prefix]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Scheduler/Cinder_config[DEFAULT/scheduler_driver]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Scheduler/Cinder_config[DEFAULT/scheduler_driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/default_availability_zone]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/default_availability_zone]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/ssl_ca_file]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/ssl_ca_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/service_protocol]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/service_protocol]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/admin_user]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/admin_user]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/verbose]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/verbose]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/max_overflow]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/max_overflow]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/control_exchange]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/control_exchange]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/enable_v1_api]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/enable_v1_api]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_port]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/min_pool_size]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/min_pool_size]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_virtual_host]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_virtual_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/amqp_durable_queues]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/amqp_durable_queues]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_password]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[database/connection]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[database/connection]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volumes_dir]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Cinder_config[DEFAULT/volumes_dir]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[DEFAULT/rpc_backend]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[DEFAULT/rpc_backend]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_userid]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/rabbit_userid]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/identity_uri]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/identity_uri]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_certfile]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder/Cinder_config[oslo_messaging_rabbit/kombu_ssl_certfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Exec[cinder-manage db_sync]: Dependency Package[cinder-scheduler] has failures: true
Notice: /Stage[main]/Cinder::Api/Exec[cinder-manage db_sync]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Api/Exec[cinder-manage db_sync]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Exec[cinder-manage db_sync]: Triggered 'refresh' from 1 events
Info: /Stage[main]/Cinder::Api/Exec[cinder-manage db_sync]: Scheduling refresh of Service[cinder-scheduler]
Info: /Stage[main]/Cinder::Api/Exec[cinder-manage db_sync]: Scheduling refresh of Service[cinder-volume]
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_protocol]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/auth_protocol]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_user]/value: value changed '%SERVICE_USER%' to 'glance'
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_user]: Scheduling refresh of Exec[glance-manage db_sync]
Info: /Stage[main]/Glance::Registry/Glance_registry_config[keystone_authtoken/admin_user]: Scheduling refresh of Service[glance-registry]
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install nova-scheduler' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Error: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Package[nova-scheduler]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install nova-scheduler' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Notice: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[database/idle_timeout]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/admin_password]: Dependency Package[cinder-scheduler] has failures: true
Warning: /Stage[main]/Cinder::Api/Cinder_api_paste_ini[filter:authtoken/admin_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Api/Service[cinder-api]: Dependency Package[cinder-scheduler] has failures: true
Notice: /Stage[main]/Cinder::Api/Service[cinder-api]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Api/Service[cinder-api]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Volume/Service[cinder-volume]: Dependency Package[cinder-scheduler] has failures: true
Notice: /Stage[main]/Cinder::Volume/Service[cinder-volume]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Volume/Service[cinder-volume]: Skipping because of failed dependencies
Error: /Stage[main]/Cinder::Volume/Service[cinder-volume]: Failed to call refresh: Execution of '/sbin/status cinder-volume' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Cinder::Volume/Service[cinder-volume]: Execution of '/sbin/status cinder-volume' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Service[tgtd]: Dependency Package[cinder-scheduler] has failures: true
Notice: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Service[tgtd]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Volume::Iscsi/Cinder::Backend::Iscsi[DEFAULT]/Service[tgtd]: Skipping because of failed dependencies
Notice: /Stage[main]/Cinder::Scheduler/Service[cinder-scheduler]: Dependency Package[cinder-scheduler] has failures: true
Notice: /Stage[main]/Cinder::Scheduler/Service[cinder-scheduler]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Cinder::Scheduler/Service[cinder-scheduler]: Skipping because of failed dependencies
Error: /Stage[main]/Cinder::Scheduler/Service[cinder-scheduler]: Failed to call refresh: Could not find init script or upstart conf file for 'cinder-scheduler'
Error: /Stage[main]/Cinder::Scheduler/Service[cinder-scheduler]: Could not find init script or upstart conf file for 'cinder-scheduler'
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[ipsec/ipsec_status_check_interval]: Dependency Package[openswan] has failures: true
Warning: /Stage[main]/Neutron::Agents::Vpnaas/Neutron_vpnaas_agent_config[ipsec/ipsec_status_check_interval]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Config/File[rabbitmq-env.config]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Config/File[rabbitmq-env.config]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Service/Service[rabbitmq-server]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Service/Service[rabbitmq-server]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Rabbitmq_vhost[/]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Main/Rabbitmq_vhost[/]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Rabbitmq_user[openstack]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Main/Rabbitmq_user[openstack]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Management/Rabbitmq_user[guest]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Management/Rabbitmq_user[guest]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Install::Rabbitmqadmin/Staging::File[rabbitmqadmin]/Exec[/var/lib/rabbitmq/rabbitmqadmin]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Install::Rabbitmqadmin/Staging::File[rabbitmqadmin]/Exec[/var/lib/rabbitmq/rabbitmqadmin]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq::Install::Rabbitmqadmin/File[/usr/local/bin/rabbitmqadmin]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq::Install::Rabbitmqadmin/File[/usr/local/bin/rabbitmqadmin]: Skipping because of failed dependencies
Notice: /Stage[main]/Rabbitmq/Anchor[rabbitmq::end]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Rabbitmq/Anchor[rabbitmq::end]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[flat]/Neutron_plugin_ml2[ml2_type_flat/flat_networks]/ensure: created
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[flat]/Neutron_plugin_ml2[ml2_type_flat/flat_networks]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Plugins::Ml2/Neutron::Plugins::Ml2::Type_driver[flat]/Neutron_plugin_ml2[ml2_type_flat/flat_networks]: Scheduling refresh of Exec[neutron-db-sync]
Notice: /Stage[main]/Keystone/File[/var/cache/keystone]/ensure: created
Error: Could not update: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install keystone' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Wrapped exception:
Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install keystone' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Error: /Stage[main]/Keystone/Package[keystone]/ensure: change from purged to latest failed: Could not update: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install keystone' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Notice: /Group[keystone]: Dependency Package[keystone] has failures: true
Warning: /Group[keystone]: Skipping because of failed dependencies
Notice: /User[keystone]: Dependency Package[keystone] has failures: true
Warning: /User[keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/File[/var/lib/keystone]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/File[/var/lib/keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/File[/var/log/keystone]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/File[/var/log/keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/File[/etc/keystone]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/File[/etc/keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/File[/etc/keystone/keystone.conf]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/File[/etc/keystone/keystone.conf]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_hosts]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_hosts]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[fernet_tokens/key_repository]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[fernet_tokens/key_repository]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_virtual_host]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_virtual_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[signing/keyfile]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[signing/keyfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[catalog/driver]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[catalog/driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[cache/debug_cache_backend]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[cache/debug_cache_backend]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[ssl/enable]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[ssl/enable]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[token/provider]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[token/provider]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_password]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_host]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[memcache/servers]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[memcache/servers]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/log_file]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/log_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[revoke/driver]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[revoke/driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_version]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_version]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[signing/key_size]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[signing/key_size]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/max_token_size]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/max_token_size]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_ca_certs]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_ca_certs]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_endpoint]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_endpoint]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[token/caching]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[token/caching]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[paste_deploy/config_file]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[paste_deploy/config_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[fernet_tokens/max_active_keys]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[fernet_tokens/max_active_keys]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_port]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_userid]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_userid]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[signing/ca_certs]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[signing/ca_certs]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[signing/ca_key]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[signing/ca_key]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/notification_topics]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/notification_topics]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_workers]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_workers]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/use_syslog]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/use_syslog]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/compute_port]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/compute_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/debug]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/debug]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[signing/certfile]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[signing/certfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_bind_host]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_bind_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_keyfile]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_keyfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[catalog/template_file]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[catalog/template_file]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_ha_queues]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_ha_queues]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[token/driver]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[token/driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_bind_host]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_bind_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_use_ssl]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_use_ssl]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_token]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_token]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/log_dir]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/log_dir]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[cache/enabled]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[cache/enabled]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/notification_driver]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/notification_driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_endpoint]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/public_endpoint]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_port]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[cache/backend_argument]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[cache/backend_argument]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_port]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/rabbit_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/control_exchange]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/control_exchange]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[signing/cert_subject]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[signing/cert_subject]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_certfile]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/kombu_ssl_certfile]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[token/expiration]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[token/expiration]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/notification_format]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/notification_format]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[database/connection]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[database/connection]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[database/idle_timeout]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[database/idle_timeout]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_workers]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/admin_workers]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Keystone_config[cache/backend]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[cache/backend]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/admin_password]/value: value changed '[old secret redacted]' to '[new secret redacted]'
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/admin_password]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_userid]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/admin_tenant_name]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_api_config[filter:authtoken/admin_tenant_name]: Scheduling refresh of Service[neutron-server]
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/auth_insecure]/ensure: created
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/auth_insecure]: Scheduling refresh of Service[neutron-metadata]
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install nova-api' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Error: /Stage[main]/Nova::Api/Nova::Generic_service[api]/Package[nova-api]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install nova-api' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/admin_tenant_name]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/admin_tenant_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_uri]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_uri]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/admin_user]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/admin_user]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_port]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/admin_password]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/admin_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_admin_prefix]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_admin_prefix]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_protocol]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_protocol]: Skipping because of failed dependencies
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install openvswitch-datapath-dkms' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package openvswitch-datapath-dkms
Error: /Stage[main]/Vswitch::Ovs/Package[openvswitch-datapath-dkms]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install openvswitch-datapath-dkms' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package openvswitch-datapath-dkms
Notice: /Stage[main]/Vswitch::Ovs/Exec[rebuild-ovsmod]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Vswitch::Ovs/Exec[rebuild-ovsmod]: Skipping because of failed dependencies
Notice: /Package[openvswitch-switch]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Package[openvswitch-switch]: Skipping because of failed dependencies
Notice: /Stage[main]/Vswitch::Ovs/Service[openvswitch]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Vswitch::Ovs/Service[openvswitch]: Skipping because of failed dependencies
Notice: /Package[neutron-ovs-agent]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Package[neutron-ovs-agent]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/local_ip]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/local_ip]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/enable_distributed_routing]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/enable_distributed_routing]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/tunnel_bridge]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/tunnel_bridge]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/enable_tunneling]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/enable_tunneling]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/integration_bridge]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/integration_bridge]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[securitygroup/firewall_driver]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[securitygroup/firewall_driver]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/bridge_mappings]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[ovs/bridge_mappings]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/arp_responder]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/arp_responder]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/polling_interval]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/polling_interval]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/vxlan_udp_port]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/vxlan_udp_port]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/l2_population]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/l2_population]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/tunnel_types]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Neutron_agent_ovs[agent/tunnel_types]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_host]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova::Api/Nova_paste_api_ini[filter:authtoken/auth_host]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/admin_tenant_name]/value: value changed '%SERVICE_TENANT_NAME%' to 'services'
Info: /Stage[main]/Neutron::Agents::Metadata/Neutron_metadata_agent_config[DEFAULT/admin_tenant_name]: Scheduling refresh of Service[neutron-metadata]
Notice: /Stage[main]/Main/Rabbitmq_user_permissions[openstack@/]: Dependency Package[rabbitmq-server] has failures: true
Warning: /Stage[main]/Main/Rabbitmq_user_permissions[openstack@/]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]/ensure: created
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron::Server/Neutron_config[DEFAULT/l3_ha]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Keystone/Keystone_config[DEFAULT/verbose]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Keystone_config[DEFAULT/verbose]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Db::Sync/Exec[keystone-manage db_sync]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Keystone::Db::Sync/Exec[keystone-manage db_sync]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Db::Sync/Exec[keystone-manage db_sync]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone/Exec[keystone-manage pki_setup]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Keystone/Exec[keystone-manage pki_setup]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Service/Service[keystone]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Keystone::Service/Service[keystone]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Service/Service[keystone]: Skipping because of failed dependencies
Error: Could not prefetch keystone_service provider 'openstack': Insufficient credentials to authenticate
Notice: /Stage[main]/Main/Keystone_service[neutron]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_service[neutron]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_service[neutron]: Skipping because of failed dependencies
Error: Could not prefetch keystone_endpoint provider 'openstack': Insufficient credentials to authenticate
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/neutron]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/neutron]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_endpoint[G14Classified/neutron]: Skipping because of failed dependencies
Error: Could not prefetch keystone_user provider 'openstack': Insufficient credentials to authenticate
Notice: /Stage[main]/Main/Keystone_user[neutron]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user[neutron]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user[neutron]: Skipping because of failed dependencies
Error: Could not prefetch keystone_tenant provider 'openstack': Insufficient credentials to authenticate
Notice: /Stage[main]/Main/Keystone_tenant[admin]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_tenant[admin]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_tenant[admin]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_service[cinderv2]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_service[cinderv2]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_service[cinderv2]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user[nova]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user[nova]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user[nova]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_tenant[services]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_tenant[services]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_tenant[services]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_user[glance]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_user[glance]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_user[glance]: Skipping because of failed dependencies
Error: Could not prefetch keystone_role provider 'openstack': Insufficient credentials to authenticate
Notice: /Stage[main]/Main/Keystone_role[admin]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_role[admin]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_role[admin]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[glance@services]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[glance@services]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[glance@services]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Endpoint/Keystone::Resource::Service_identity[keystone]/Keystone_service[keystone]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Keystone::Endpoint/Keystone::Resource::Service_identity[keystone]/Keystone_service[keystone]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Endpoint/Keystone::Resource::Service_identity[keystone]/Keystone_service[keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Keystone::Endpoint/Keystone::Resource::Service_identity[keystone]/Keystone_endpoint[G14Classified/keystone]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Keystone::Endpoint/Keystone::Resource::Service_identity[keystone]/Keystone_endpoint[G14Classified/keystone]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Keystone::Endpoint/Keystone::Resource::Service_identity[keystone]/Keystone_endpoint[G14Classified/keystone]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_service[cinder]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_service[cinder]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_service[cinder]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_service[glance]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_service[glance]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_service[glance]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[nova@services]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[nova@services]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[nova@services]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user[admin]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user[admin]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user[admin]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[admin@services]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[admin@services]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[admin@services]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[admin@admin]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[admin@admin]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[admin@admin]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user[cinder]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user[cinder]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user[cinder]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_tenant[demo]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_tenant[demo]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_tenant[demo]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/notify_nova_on_port_status_changes]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/notify_nova_on_port_status_changes]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/notify_nova_on_port_status_changes]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_auth_url]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_auth_url]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_auth_url]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/send_events_interval]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/send_events_interval]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/send_events_interval]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_password]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_password]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_password]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_region_name]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_region_name]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_region_name]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/notify_nova_on_port_data_changes]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/notify_nova_on_port_data_changes]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/notify_nova_on_port_data_changes]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_username]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_username]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_admin_username]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/cinderv2]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/cinderv2]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_endpoint[G14Classified/cinderv2]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user[demo]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user[demo]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user[demo]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_endpoint[G14Classified/glance]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_endpoint[G14Classified/glance]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Keystone::Auth/Keystone::Resource::Service_identity[glance]/Keystone_endpoint[G14Classified/glance]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/cinder]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/cinder]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_endpoint[G14Classified/cinder]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_service[nova]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_service[nova]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_service[nova]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/nova]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_endpoint[G14Classified/nova]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_endpoint[G14Classified/nova]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[neutron@services]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[neutron@services]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[neutron@services]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_role[demo]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_role[demo]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_role[demo]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[demo@demo]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[demo@demo]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[demo@demo]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_url]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_url]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Neutron_config[DEFAULT/nova_url]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server::Notifications/Nova_admin_tenant_id_setter[nova_admin_tenant_id]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server::Notifications/Nova_admin_tenant_id_setter[nova_admin_tenant_id]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server::Notifications/Nova_admin_tenant_id_setter[nova_admin_tenant_id]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Keystone_user_role[cinder@services]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Keystone_user_role[cinder@services]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Keystone_user_role[cinder@services]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/auth_url]: Dependency Package[glance-api] has failures: true
Warning: /Stage[main]/Glance::Api/Glance_cache_config[DEFAULT/auth_url]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]: Dependency Package[glance-api] has failures: true
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]: Skipping because of failed dependencies
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:57:03.441 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 10 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:57:13.447 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 9 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:57:23.448 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 8 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:57:33.453 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 7 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:57:43.455 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 6 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:57:53.462 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 5 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:03.473 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 4 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:13.478 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 3 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:23.483 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 2 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:33.488 16004 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 1 attempts left.
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 CRITICAL glance [-] DBConnectionError: (OperationalError) (2003, "Can't connect to MySQL server on '192.168.247.121' (111)") None None
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance Traceback (most recent call last):
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/bin/glance-manage", line 10, in <module>
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     sys.exit(main())
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/glance/cmd/manage.py", line 303, in main
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     return CONF.command.action_fn()
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/glance/cmd/manage.py", line 171, in sync
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     CONF.command.current_version)
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/glance/cmd/manage.py", line 114, in sync
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     migration.db_sync(db_api.get_engine(),
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/glance/db/sqlalchemy/api.py", line 97, in get_engine
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     facade = _create_facade_lazily()
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/glance/db/sqlalchemy/api.py", line 87, in _create_facade_lazily
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     _FACADE = session.EngineFacade.from_config(CONF)
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 880, in from_config
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     retry_interval=conf.database.retry_interval)
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 796, in __init__
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     **engine_kwargs)
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 413, in create_engine
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     _test_connection(engine, max_retries, retry_interval)
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 591, in _test_connection
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance     six.reraise(type(de_ref), de_ref)
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance   File "<string>", line 2, in reraise
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance DBConnectionError: (OperationalError) (2003, "Can't connect to MySQL server on '192.168.247.121' (111)") None None
Notice: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]/returns: 2015-08-10 22:58:43.489 16004 TRACE glance 
Error: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]: Failed to call refresh: glance-manage --config-file=/etc/glance/glance-registry.conf db_sync returned 1 instead of one of [0]
Error: /Stage[main]/Glance::Registry/Exec[glance-manage db_sync]: glance-manage --config-file=/etc/glance/glance-registry.conf db_sync returned 1 instead of one of [0]
Notice: /Stage[main]/Glance::Registry/Service[glance-registry]: Dependency Package[glance-api] has failures: true
Notice: /Stage[main]/Glance::Registry/Service[glance-registry]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Glance::Registry/Service[glance-registry]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Glance::Registry/Service[glance-registry]: Skipping because of failed dependencies
Error: /Stage[main]/Glance::Registry/Service[glance-registry]: Failed to call refresh: Execution of '/sbin/status glance-registry' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Glance::Registry/Service[glance-registry]: Execution of '/sbin/status glance-registry' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Glance::Api/Service[glance-api]: Dependency Package[glance-api] has failures: true
Notice: /Stage[main]/Glance::Api/Service[glance-api]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Glance::Api/Service[glance-api]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Glance::Api/Service[glance-api]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Exec[retrieve_cirros_image]: Dependency Package[glance-api] has failures: true
Notice: /Stage[main]/Main/Exec[retrieve_cirros_image]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Main/Exec[retrieve_cirros_image]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Main/Exec[retrieve_cirros_image]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Exec[add_cirros_image]: Dependency Package[glance-api] has failures: true
Notice: /Stage[main]/Main/Exec[add_cirros_image]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Main/Exec[add_cirros_image]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Main/Exec[add_cirros_image]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/File[/tmp/cirros-0.3.4-x86_64-disk.img]: Dependency Package[glance-api] has failures: true
Notice: /Stage[main]/Main/File[/tmp/cirros-0.3.4-x86_64-disk.img]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Main/File[/tmp/cirros-0.3.4-x86_64-disk.img]: Dependency Package[keystone] has failures: true
Warning: /Stage[main]/Main/File[/tmp/cirros-0.3.4-x86_64-disk.img]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova/Exec[post-nova_config]: Dependency Package[nova-api] has failures: true
Warning: /Stage[main]/Nova/Exec[post-nova_config]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova/Exec[post-nova_config]: Triggered 'refresh' from 79 events
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-api]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-scheduler]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-conductor]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-consoleauth]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-cert]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-objectstore]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-compute]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Service[nova-vncproxy]
Info: /Stage[main]/Nova/Exec[post-nova_config]: Scheduling refresh of Exec[nova-db-sync]
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Api/Exec[nova-db-sync]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:58:44.677 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 10 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:58:54.688 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 9 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:59:04.695 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 8 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:59:14.703 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 7 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:59:24.710 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 6 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:59:34.721 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 5 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:59:44.730 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 4 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 22:59:54.740 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 3 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:04.751 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 2 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:14.756 16083 WARNING oslo_db.sqlalchemy.session [-] SQL connection failed. 1 attempts left.
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 CRITICAL nova [-] DBConnectionError: (OperationalError) (2003, "Can't connect to MySQL server on '192.168.247.121' (111)") None None
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova Traceback (most recent call last):
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/bin/nova-manage", line 10, in <module>
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     sys.exit(main())
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/cmd/manage.py", line 1385, in main
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     ret = fn(*fn_args, **fn_kwargs)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/cmd/manage.py", line 912, in sync
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     return migration.db_sync(version)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/migration.py", line 26, in db_sync
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     return IMPL.db_sync(version=version, database=database)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/sqlalchemy/migration.py", line 53, in db_sync
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     current_version = db_version(database)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/sqlalchemy/migration.py", line 66, in db_version
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     return versioning_api.db_version(get_engine(database), repository)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/sqlalchemy/migration.py", line 41, in get_engine
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     return db_session.get_engine()
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/sqlalchemy/api.py", line 173, in get_engine
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     facade = _create_facade_lazily(_MAIN_FACADE, conf_group)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/sqlalchemy/api.py", line 167, in _create_facade_lazily
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     _ENGINE_FACADE[facade] = _create_facade(conf_group)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/nova/db/sqlalchemy/api.py", line 159, in _create_facade
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     retry_interval=conf_group.retry_interval)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 796, in __init__
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     **engine_kwargs)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 413, in create_engine
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     _test_connection(engine, max_retries, retry_interval)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 591, in _test_connection
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova     six.reraise(type(de_ref), de_ref)
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova   File "<string>", line 2, in reraise
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova DBConnectionError: (OperationalError) (2003, "Can't connect to MySQL server on '192.168.247.121' (111)") None None
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: 2015-08-10 23:00:24.767 16083 TRACE nova 
Notice: /Stage[main]/Nova::Api/Exec[nova-db-sync]/returns: Command failed, please check log for more info
Error: /Stage[main]/Nova::Api/Exec[nova-db-sync]: Failed to call refresh: /usr/bin/nova-manage db sync returned 1 instead of one of [0]
Error: /Stage[main]/Nova::Api/Exec[nova-db-sync]: /usr/bin/nova-manage db sync returned 1 instead of one of [0]
Notice: /Stage[main]/Nova::Vncproxy/Nova::Generic_service[vncproxy]/Service[nova-vncproxy]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Vncproxy/Nova::Generic_service[vncproxy]/Service[nova-vncproxy]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Vncproxy/Nova::Generic_service[vncproxy]/Service[nova-vncproxy]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Vncproxy/Nova::Generic_service[vncproxy]/Service[nova-vncproxy]: Failed to call refresh: Execution of '/sbin/status nova-novncproxy' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Vncproxy/Nova::Generic_service[vncproxy]/Service[nova-vncproxy]: Execution of '/sbin/status nova-novncproxy' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Nova::Objectstore/Nova::Generic_service[objectstore]/Service[nova-objectstore]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Objectstore/Nova::Generic_service[objectstore]/Service[nova-objectstore]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Objectstore/Nova::Generic_service[objectstore]/Service[nova-objectstore]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Objectstore/Nova::Generic_service[objectstore]/Service[nova-objectstore]: Failed to call refresh: Execution of '/sbin/status nova-objectstore' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Objectstore/Nova::Generic_service[objectstore]/Service[nova-objectstore]: Execution of '/sbin/status nova-objectstore' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Nova::Consoleauth/Nova::Generic_service[consoleauth]/Service[nova-consoleauth]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Consoleauth/Nova::Generic_service[consoleauth]/Service[nova-consoleauth]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Consoleauth/Nova::Generic_service[consoleauth]/Service[nova-consoleauth]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Consoleauth/Nova::Generic_service[consoleauth]/Service[nova-consoleauth]: Failed to call refresh: Execution of '/sbin/status nova-consoleauth' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Consoleauth/Nova::Generic_service[consoleauth]/Service[nova-consoleauth]: Execution of '/sbin/status nova-consoleauth' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Nova::Api/Nova::Generic_service[api]/Service[nova-api]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Api/Nova::Generic_service[api]/Service[nova-api]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Api/Nova::Generic_service[api]/Service[nova-api]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Api/Nova::Generic_service[api]/Service[nova-api]: Failed to call refresh: Could not find init script or upstart conf file for 'nova-api'
Error: /Stage[main]/Nova::Api/Nova::Generic_service[api]/Service[nova-api]: Could not find init script or upstart conf file for 'nova-api'
Notice: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Service[nova-scheduler]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Service[nova-scheduler]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Service[nova-scheduler]: Dependency Package[nova-scheduler] has failures: true
Warning: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Service[nova-scheduler]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Service[nova-scheduler]: Failed to call refresh: Could not find init script or upstart conf file for 'nova-scheduler'
Error: /Stage[main]/Nova::Scheduler/Nova::Generic_service[scheduler]/Service[nova-scheduler]: Could not find init script or upstart conf file for 'nova-scheduler'
Notice: /Stage[main]/Nova::Conductor/Nova::Generic_service[conductor]/Service[nova-conductor]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Conductor/Nova::Generic_service[conductor]/Service[nova-conductor]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Conductor/Nova::Generic_service[conductor]/Service[nova-conductor]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Conductor/Nova::Generic_service[conductor]/Service[nova-conductor]: Failed to call refresh: Execution of '/sbin/status nova-conductor' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Conductor/Nova::Generic_service[conductor]/Service[nova-conductor]: Execution of '/sbin/status nova-conductor' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Nova::Compute/Nova::Generic_service[compute]/Service[nova-compute]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Compute/Nova::Generic_service[compute]/Service[nova-compute]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Nova::Compute/Nova::Generic_service[compute]/Service[nova-compute]: Dependency Service[libvirt] has failures: true
Warning: /Stage[main]/Nova::Compute/Nova::Generic_service[compute]/Service[nova-compute]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Compute/Nova::Generic_service[compute]/Service[nova-compute]: Failed to call refresh: Execution of '/sbin/status nova-compute' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Nova::Compute/Nova::Generic_service[compute]/Service[nova-compute]: Execution of '/sbin/status nova-compute' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Nova::Api/Openstacklib::Service_validation[nova-api]/Exec[execute nova-api validation]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Api/Openstacklib::Service_validation[nova-api]/Exec[execute nova-api validation]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Api/Openstacklib::Service_validation[nova-api]/Exec[execute nova-api validation]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova::Api/Openstacklib::Service_validation[nova-api]/Anchor[create nova-api anchor]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Api/Openstacklib::Service_validation[nova-api]/Anchor[create nova-api anchor]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Nova::Api/Openstacklib::Service_validation[nova-api]/Anchor[create nova-api anchor]: Skipping because of failed dependencies
Notice: /Stage[main]/Nova/Exec[networking-refresh]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova/Exec[networking-refresh]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Nova/Exec[networking-refresh]: Dependency Service[libvirt] has failures: true
Warning: /Stage[main]/Nova/Exec[networking-refresh]: Skipping because of failed dependencies
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install nova-cert' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Error: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Package[nova-cert]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install nova-cert' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 openstack-dashboard-cloudbase-theme : Depends: openstack-dashboard (= 1:2015.1.0-0ubuntu1~cloud0) but 1:2015.1.1-0ubuntu1 is to be installed
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).
Notice: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Service[nova-cert]: Dependency Package[nova-api] has failures: true
Notice: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Service[nova-cert]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Service[nova-cert]: Dependency Package[nova-cert] has failures: true
Warning: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Service[nova-cert]: Skipping because of failed dependencies
Error: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Service[nova-cert]: Failed to call refresh: Could not find init script or upstart conf file for 'nova-cert'
Error: /Stage[main]/Nova::Cert/Nova::Generic_service[cert]/Service[nova-cert]: Could not find init script or upstart conf file for 'nova-cert'
Notice: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]/ensure: created
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-server]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Exec[neutron-db-sync]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-l3]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-metadata]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-dhcp-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-lbaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-vpnaas-service]
Info: /Stage[main]/Neutron/Neutron_config[oslo_messaging_rabbit/rabbit_port]: Scheduling refresh of Service[neutron-metering-service]
Notice: /Stage[main]/Neutron::Agents::Metering/Service[neutron-metering-service]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Agents::Metering/Service[neutron-metering-service]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Agents::Metering/Service[neutron-metering-service]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Agents::Metering/Service[neutron-metering-service]: Failed to call refresh: Execution of '/sbin/status neutron-metering-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Neutron::Agents::Metering/Service[neutron-metering-service]: Execution of '/sbin/status neutron-metering-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Neutron::Agents::Dhcp/Service[neutron-dhcp-service]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Agents::Dhcp/Service[neutron-dhcp-service]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Agents::Dhcp/Service[neutron-dhcp-service]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Agents::Dhcp/Service[neutron-dhcp-service]: Failed to call refresh: Execution of '/sbin/status neutron-dhcp-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Neutron::Agents::Dhcp/Service[neutron-dhcp-service]: Execution of '/sbin/status neutron-dhcp-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Neutron::Agents::L3/Service[neutron-l3]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Agents::L3/Service[neutron-l3]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Agents::L3/Service[neutron-l3]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Agents::L3/Service[neutron-l3]: Failed to call refresh: Execution of '/sbin/status neutron-l3-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Neutron::Agents::L3/Service[neutron-l3]: Execution of '/sbin/status neutron-l3-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Neutron::Agents::Lbaas/Service[neutron-lbaas-service]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Agents::Lbaas/Service[neutron-lbaas-service]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Agents::Lbaas/Service[neutron-lbaas-service]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Agents::Lbaas/Service[neutron-lbaas-service]: Failed to call refresh: Execution of '/sbin/status neutron-lbaas-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Neutron::Agents::Lbaas/Service[neutron-lbaas-service]: Execution of '/sbin/status neutron-lbaas-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Neutron::Agents::Metadata/Service[neutron-metadata]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Agents::Metadata/Service[neutron-metadata]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Agents::Metadata/Service[neutron-metadata]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Agents::Metadata/Service[neutron-metadata]: Failed to call refresh: Execution of '/sbin/status neutron-metadata-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Neutron::Agents::Metadata/Service[neutron-metadata]: Execution of '/sbin/status neutron-metadata-agent' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns: Traceback (most recent call last):
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/bin/neutron-db-manage", line 10, in <module>
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     sys.exit(main())
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/neutron/db/migration/cli.py", line 238, in main
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     CONF.command.func(config, CONF.command.name)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/neutron/db/migration/cli.py", line 105, in do_upgrade
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     run_sanity_checks(config, revision)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/neutron/db/migration/cli.py", line 229, in run_sanity_checks
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     script_dir.run_env()
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/alembic/script.py", line 382, in run_env
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     util.load_python_file(self.dir, 'env.py')
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/alembic/util.py", line 241, in load_python_file
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     module = load_module_py(module_id, path)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/alembic/compat.py", line 79, in load_module_py
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     mod = imp.load_source(module_id, path, fp)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/neutron/db/migration/alembic_migrations/env.py", line 109, in <module>
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     run_migrations_online()
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/neutron/db/migration/alembic_migrations/env.py", line 90, in run_migrations_online
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     engine = session.create_engine(neutron_config.database.connection)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 413, in create_engine
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     _test_connection(engine, max_retries, retry_interval)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/dist-packages/oslo_db/sqlalchemy/session.py", line 591, in _test_connection
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:     six.reraise(type(de_ref), de_ref)
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns:   File "<string>", line 2, in reraise
Notice: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]/returns: oslo_db.exception.DBConnectionError: (OperationalError) (2003, "Can't connect to MySQL server on '192.168.247.121' (111)") None None
Error: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]: Failed to call refresh: neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugin.ini upgrade head returned 1 instead of one of [0]
Error: /Stage[main]/Neutron::Server/Exec[neutron-db-sync]: neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugin.ini upgrade head returned 1 instead of one of [0]
Notice: /Stage[main]/Neutron::Server/Service[neutron-server]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Server/Service[neutron-server]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Neutron::Server/Service[neutron-server]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Server/Service[neutron-server]: Failed to call refresh: Execution of '/sbin/status neutron-server' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Error: /Stage[main]/Neutron::Server/Service[neutron-server]: Execution of '/sbin/status neutron-server' returned 1: status: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused
Notice: Puppet::Type::Neutron_network::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron net-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 10 sec.
Notice: Puppet::Type::Neutron_network::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron net-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 8 sec.
Notice: Puppet::Type::Neutron_network::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron net-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 5 sec.
Notice: Puppet::Type::Neutron_network::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron net-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 3 sec.
Notice: Puppet::Type::Neutron_network::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron net-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 1 sec.
Error: Could not prefetch neutron_network provider 'neutron': Can't retrieve net-list because Neutron or Keystone API is not available.
Notice: /Stage[main]/Main/Neutron_network[private]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Neutron_network[private]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Neutron_network[private]: Skipping because of failed dependencies
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 10 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 7 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 5 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 3 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 0 sec.
Error: Could not prefetch neutron_subnet provider 'neutron': Can't retrieve subnet-list because Neutron or Keystone API is not available.
Notice: /Stage[main]/Main/Neutron_subnet[private_subnet]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Neutron_subnet[private_subnet]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Neutron_subnet[private_subnet]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Neutron_network[public]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Neutron_network[public]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Neutron_network[public]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Neutron_subnet[public_subnet]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Neutron_subnet[public_subnet]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Neutron_subnet[public_subnet]: Skipping because of failed dependencies
Notice: Puppet::Type::Neutron_router::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron router-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 10 sec.
Notice: Puppet::Type::Neutron_router::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron router-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 7 sec.
Notice: Puppet::Type::Neutron_router::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron router-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 5 sec.
Notice: Puppet::Type::Neutron_router::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron router-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 3 sec.
Notice: Puppet::Type::Neutron_router::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron router-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 0 sec.
Error: Could not prefetch neutron_router provider 'neutron': Can't retrieve router-list because Neutron or Keystone API is not available.
Notice: /Stage[main]/Main/Neutron_router[demo_router]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Neutron_router[demo_router]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Neutron_router[demo_router]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Service[neutron-vpnaas-service]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Service[neutron-vpnaas-service]: Dependency Service[mysqld] has failures: true
Notice: /Stage[main]/Neutron::Agents::Vpnaas/Service[neutron-vpnaas-service]: Dependency Package[openswan] has failures: true
Warning: /Stage[main]/Neutron::Agents::Vpnaas/Service[neutron-vpnaas-service]: Skipping because of failed dependencies
Error: /Stage[main]/Neutron::Agents::Vpnaas/Service[neutron-vpnaas-service]: Failed to call refresh: Could not find init script or upstart conf file for 'neutron-vpn-agent'
Error: /Stage[main]/Neutron::Agents::Vpnaas/Service[neutron-vpnaas-service]: Could not find init script or upstart conf file for 'neutron-vpn-agent'
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 9 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 7 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 5 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 2 sec.
Notice: Puppet::Type::Neutron_subnet::ProviderNeutron: Unable to complete neutron request due to non-fatal error: "Execution of '/usr/bin/neutron subnet-list --format=csv --column=id --quote=none' returned 1: Unable to establish connection to http://192.168.247.121:5000/v2.0/tokens". Retrying for 0 sec.
Error: Could not prefetch neutron_router_interface provider 'neutron': Can't retrieve subnet-list because Neutron or Keystone API is not available.
Notice: /Stage[main]/Main/Neutron_router_interface[demo_router:private_subnet]: Dependency Package[keystone] has failures: true
Notice: /Stage[main]/Main/Neutron_router_interface[demo_router:private_subnet]: Dependency Service[mysqld] has failures: true
Warning: /Stage[main]/Main/Neutron_router_interface[demo_router:private_subnet]: Skipping because of failed dependencies
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Service[neutron-ovs-agent-service]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Neutron::Agents::Ml2::Ovs/Service[neutron-ovs-agent-service]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Neutron::Agents::Ml2::Ovs/Service[neutron-ovs-agent-service]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat.out]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat.out]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat.out]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat.out]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat::Fragment[interface-br-ex]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-br-ex]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat::Fragment[interface-br-ex]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-br-ex]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat::Fragment[interface-br-ex]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-br-ex]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat::Fragment[interface-br-ex]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-br-ex]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Network::Interface[lo]/Concat::Fragment[interface-lo]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/05_interface-lo]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Network::Interface[lo]/Concat::Fragment[interface-lo]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/05_interface-lo]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Network::Interface[lo]/Concat::Fragment[interface-lo]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/05_interface-lo]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Network::Interface[lo]/Concat::Fragment[interface-lo]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/05_interface-lo]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments.concat]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[eth0]/Concat::Fragment[interface-eth0]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-eth0]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[eth0]/Concat::Fragment[interface-eth0]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-eth0]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[eth0]/Concat::Fragment[interface-eth0]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-eth0]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[eth0]/Concat::Fragment[interface-eth0]/File[/var/lib/puppet/concat/_etc_network_interfaces/fragments/10_interface-eth0]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/Exec[concat_/etc/network/interfaces]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/Exec[concat_/etc/network/interfaces]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/Exec[concat_/etc/network/interfaces]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/Exec[concat_/etc/network/interfaces]: Skipping because of failed dependencies
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/etc/network/interfaces]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/etc/network/interfaces]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/etc/network/interfaces]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Main/Network::Interface[br-ex]/Concat[/etc/network/interfaces]/File[/etc/network/interfaces]: Skipping because of failed dependencies
Notice: /Stage[main]/Network/Exec[/sbin/ifdown -a && /sbin/ifup -a]: Dependency Vs_port[eth0] has failures: true
Notice: /Stage[main]/Network/Exec[/sbin/ifdown -a && /sbin/ifup -a]: Dependency Package[openvswitch-datapath-dkms] has failures: true
Notice: /Stage[main]/Network/Exec[/sbin/ifdown -a && /sbin/ifup -a]: Dependency Vs_bridge[br-ex] has failures: true
Warning: /Stage[main]/Network/Exec[/sbin/ifdown -a && /sbin/ifup -a]: Skipping because of failed dependencies
Error: Could not find a suitable provider for vs_bridge
Error: Could not find a suitable provider for vs_port
Info: Creating state file /var/lib/puppet/state/state.yaml
Notice: Finished catalog run in 1429.15 seconds
iben@iben-GB-BXi7-5500:~$ 
`