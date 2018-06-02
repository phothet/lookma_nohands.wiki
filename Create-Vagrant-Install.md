```
Image Name:          RHEL 7.5
Disk:                50 GB
Network interface:   NAT1
MAC address:         080027BA5628
Disk
/        - 10GB
/boot    - 1GB
/home    - 5GB
/opt     - 5GB
/tmp     - 5GB
/var     - 5GB
/var/lib - 5GB
/var/log - 5GB
swap     - 2GB

Users: root, vagrant
Network: DHCP
Hostname: rhel75.rgnsys.local
Minimal install

Packages needed for VirtualBox Guest Additions
mount /dev/sr0 /mnt
cp /mnt/media.repo /etc/yum.repos.d/rhel7dvd.repo
chmod 644 /etc/yum.repos.d/rhel7dvd.repo

  enabled=1
  baseurl=file:///mnt/
  gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

yum clean all
subscription-manager clean
yum  --noplugins list
yum  --noplugins update
yum install bzip2 gcc make perl kernel-devel-`uname-r`

/media/cdrom/VBoxLinuxAdditions.run
vi /etc/sudoers
  vagrant ALL=(ALL) NOPASSWD: ALL

vi /etc/ssh/sshd_config
  UseDNS = no

As vagrant user
  ssh-keygen

Vagrantfile
  config.ssh.insert_key = false


```