```
Add CPU
  select and done
Add Ram
  select and done
Add Disk
  select and done
Partition Disk
  create volume goup
    create logical volume group
      add boot
      add root
      add home
      add var
      add var/log
      add opt
Install Packages
  minimal packages
Add NIC
Assign IP
  allocate IP address from the pool
Assign DNS serer IP
  Are we using AD/DNS?
    set it up
  Are we using home DNS?
  Are we using Red Hat IDM?
    set it up
  Are we using something else?
    set it up
Assign Gateway IP
  Are we using home Gateway?
  Are we using internal Gateway?
     set it up?
     or use existing one?
Add root
Add user
  Are we using just local user?
  Are we using AD/DNS user?
    set it up
  Are we using Red Hat IDM user?
    set it up
Setup NTP
  Are we using AD Domain Controller as time server?
    set it up
  Are we using Red Hat IDM as time server?
    set it up
```