.. Copyright (C) 2022-2026 Dell Inc. or its subsidiaries. All Rights Reserved.

================================
Dellemc.Powerstore Change Logs
================================

.. contents:: Topics

v3.9.1
======

Release Summary
---------------

| Release Date: 2026-12-14
| This release updates the PyPowerStore SDK to version 3.5.1 and includes dependency security updates.

Minor Changes
-------------

- Updated and verified to support PyPowerStore SDK version 3.5.1.
- Removed unreachable code from the protectionpolicy module.

Security Fixes
--------------

- Updated the minimum versions of the urllib3 (2.8.0), certifi (2026.10.23) and setuptools (84.2.1) Python dependencies to address vulnerabilities reported by dependency scanning.
- Pinned the GitHub Actions used in the CI workflows to full commit SHAs.

v3.9.0
======

Release Summary
---------------

| Release Date: 2026-06-22
| This release adds QoS policy management and file IO limit rule capabilities.

New Modules
-----------

- Added QoS Policy module for managing Quality of Service policies
- Added File IO Limit Rule module for managing file-level IO limits

Minor Changes
-------------

- Enhanced storage performance management with QoS policies
- Added granular IO control at the file system level

v3.8.1
======

Minor Changes
-------------

- Added support for PowerStore v4.2 and v4.3.

Bug Fixes
-------------

- nfs.py Hostname Regex parsing.
- Logfile is created in Ansible directory.
- Host detailed initiator configuration is not properly updated.
- Ansible modules for Powerstore require the PyPowerStore python library to be installed. Please install the library before using these modules.

v3.8.0
======

Minor Changes
-------------

- Added support for PowerStore v4.1.x.
- Fixed regex parsing of hostnames containing hypenated characters in nfs module.

Bug Fixes
-------------

- Fixed response in check mode for volume module.
- Fixed adding and removing the duplicated ip address for file_dns module.
- Added check for CHAP username/password for host module.
- Limited disabling of the Management_HTTP service by update for certificate module.
- Fixed the Windows host name format for quota module.
- Added exclusive validation for smb_server module.
- Fixed none changed when destination is empty for storage_container module.

v3.7.0
======

Minor Changes
-------------

- Host module is enhanced to support check and diff mode.
- Volume module is enhanced to support check and diff mode.

Bug Fixes
-------------

- Added support to modify size and host in the same task 
  for Volume module.

v3.6.0
======

Minor Changes
-------------

- Info module is enhanced to list SNMP Managers.

New Modules
-----------

- dellemc.powerstore.snmp_manager - Manage SNMP Managers on Dell PowerStore.

v3.5.0
======

Minor Changes
-------------

- Fixed the idempotency issue for Network module.
- Added support for check_mode and diff_mode for Network module.


v3.4.0
======

Minor Changes
-------------

- Added the support for ACL in the SMB Share module.
- Info module is enhanced to list acls.

v3.3.0
======

Minor Changes
-------------

- Added the support for PowerStore version 4.0.0.0 (Victory Release).

v3.2.0
======

Minor Changes
-------------

- Updated and verified to support PyPowerStore SDK version 3.1.0

v3.1.0
======

Minor Changes
-------------

- Added support for creating multiple NFS exports with same name but different NAS servers
- Info module is enhanced to list file interfaces, file DNS, file NIS, SMB servers and NFS servers.

New Modules
-----------

- dellemc.powerstore.file_dns - Manage file DNS on Dell PowerStore
- dellemc.powerstore.file_interface - Manage file interfaces on Dell PowerStore
- dellemc.powerstore.file_nis - Manage file NIS on Dell PowerStore
- dellemc.powerstore.nfs_server - Manage NFS servers on Dell PowerStore
- dellemc.powerstore.service_config - Manage service configurations on Dell PowerStore
- dellemc.powerstore.smb_server - Manage SMB servers on Dell PowerStore

v3.0.0
======

Minor Changes
-------------

- Added support for PowerStore 3.6.x.x.

v2.2.0
======

Minor Changes
-------------

- Added support for cloning, refreshing, and restoring filesystem.
- Added support for creating and deleting NAS server.
- Info module is enhanced to list discovered appliances.

v2.1.0
======

Minor Changes
-------------

- Bug fix for initial SMTP configuration in smtp_config module.

v2.0.0
======

Minor Changes
-------------

- Added support for PowerStore Medusa 3.5.x.
- Added support for manual appliance selection in volume module.
- Added support for replication group in replication session module to perform async vVOL replication.
- Info module is enhanced to list storage containers and replication group.

New Modules
-----------

- dellemc.powerstore.storage_container - Manage Storage Containers on Dell PowerStore

v1.9.0
======

Minor Changes
-------------

- Added support for app_type, and app_type_other in volume module.
- Added support for config_type, flr_attributes, host_io_size, file_events_publishing_mode and is_async_mtime_enabled in filesystem module.
- Info module is enhanced to list vCenters and virtual volumes.

New Modules
-----------

- dellemc.powerstore.vcenter - Manage vCenter on Dell PowerStore

v1.8.0
======

Minor Changes
-------------

- Added support for PowerStore version 3.2.0.0.
- Added support for host connectivity option to host and host group.
- Added support to clone, refresh and restore a volume.
- Added support to configure/remove the metro relationship for volume.
- Added support to modify the role of replication sessions.
- Updated modules to adhere with ansible community guidelines.

v1.7.0
======

Minor Changes
-------------

- Added support for cluster creation and validating cluster creation attributes.
- Added support to associate/disassociate protection policy to/from a NAS server.
- Added support to clone, refresh and restore a volume group.
- Added support to handle filesystem and NAS server replication sessions.

v1.6.0
======

Minor Changes
-------------

- Added execution environment manifest file to support building an execution environment with ansible-builder.
- Enabled the check_mode support for info module.
- Info module is enhanced to list ldap domain, ldap accounts.

New Modules
-----------

- dellemc.powerstore.ldap_account - Manage LDAP account on Dell PowerStore
- dellemc.powerstore.ldap_domain - Manage LDAP domain on Dell PowerStore

v1.5.0
======

Minor Changes
-------------

- Info module is enhanced to list dns servers, NTP servers, email notification destinations, remote support configuration, remote support contacts and SMTP configuration.
- Remote support module is added to get the details, modify the attributes, verify the connection and send a test alert.

New Modules
-----------

- dellemc.powerstore.dns - Manage DNS on Dell PowerStore
- dellemc.powerstore.email - Manage email on Dell PowerStore
- dellemc.powerstore.ntp - Manage NTP on Dell PowerStore
- dellemc.powerstore.remote_support - Manage Remote support on Dell PowerStore
- dellemc.powerstore.remote_support_contact - Manage Remote support contact on Dell PowerStore
- dellemc.powerstore.smtp_config - Manage SMTP config on Dell PowerStore

v1.4.0
======

Minor Changes
-------------

- Host module is enhanced to provide support for NVMe initiators.
- Info module is enhanced to list certificates, AD/LDAP providers and security configuration.
- Names of previously released modules have been changed from ``dellemc_powerstore_<module name>`` to ``<module name>``.

New Modules
-----------

- dellemc.powerstore.certificate - Manage Certificates on Dell PowerStore
- dellemc.powerstore.remotesystem - Manage Remote system on Dell PowerStore
- dellemc.powerstore.security_config - Manage Security config on Dell PowerStore

v1.3.0
======

Minor Changes
-------------

- Added dual licensing.
- Gather facts module is enhanced to list users, roles, networks and appliances.

New Modules
-----------

- dellemc.powerstore.cluster - Manage Cluster on Dell PowerStore
- dellemc.powerstore.job - Manage Job on Dell PowerStore
- dellemc.powerstore.local_user - Manage local user on Dell PowerStore
- dellemc.powerstore.network - Manage Network operations on Dell PowerStore
- dellemc.powerstore.role - Manage Roles on Dell PowerStore

v1.2.0
======

Minor Changes
-------------

- Gather facts module is enhanced to list remote systems, replication rules and replication sessions.
- Protection policy module is enhanced to add/remove replication rule to/from protection policy.

New Modules
-----------

- dellemc.powerstore.replicationrule - Manage Replication Rules on Dell PowerStore
- dellemc.powerstore.replicationsession - Manage Replication Session on Dell PowerStore

v1.1.0
======

Minor Changes
-------------

- Gather facts module is enhanced to list filesystems, NAS servers, NFS exports, SMB shares, tree quotas, user quotas.

New Modules
-----------

- dellemc.powerstore.filesystem - Manage File System on Dell PowerStore
- dellemc.powerstore.filesystem_snapshot - Manage Filesystem Snapshot on Dell PowerStore
- dellemc.powerstore.nasserver - Manage NAS server on Dell PowerStore
- dellemc.powerstore.nfs - Manage NFS Export on Dell PowerStore
- dellemc.powerstore.quota - Manage Quota on Dell PowerStore
- dellemc.powerstore.smbshare - Manage SMB Share on Dell PowerStore
- dellemc.powerstore.snapshot - Manage Snapshot on Dell PowerStore

v1.0.0
======

New Modules
-----------

- dellemc.powerstore.host - Managing Dell PowerStore host
- dellemc.powerstore.hostgroup - Manage host group on Dell PowerStore
- dellemc.powerstore.info - Gathering information about Dell PowerStore
- dellemc.powerstore.protectionpolicy - Manage Protection policies on Dell PowerStore
- dellemc.powerstore.snapshotrule - Manage Snapshot Rule on Dell PowerStore
- dellemc.powerstore.volume - Manage volumes on Dell PowerStore
- dellemc.powerstore.volumegroup - Manage volume group on Dell PowerStore
