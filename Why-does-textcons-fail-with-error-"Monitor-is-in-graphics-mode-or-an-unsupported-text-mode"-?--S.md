Why does textcons fail with error "Monitor is in graphics mode or an unsupported text mode" ?


OLUTION UNVERIFIED - Updated April 19 2017 at 2:45 PM - English 

Environment
Red Hat Enterprise Linux 6/7

Issue
In the iLO prompt of System, while one invokes textcons, it fails with error.

Raw
"Monitor is in graphics mode or an unsupported text mode." 


Resolution

The error is not generated from Red Hat Enterprise Linux but from the third party Software provided by hardware vendor.
Contact hardware vendor for details.
Additionally, configure serial communication as follows.
Edit /etc/sysconfig/grub
Add to end of GRUB_CMD_LINELINUX, “console=ttyS1”
Raw
GRUB_TIMEOUT=5
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="rd.lvm.lv=centos/root rd.lvm.lv=centos/swap crashkernel=auto rhgb quiet console=ttyS1"
GRUB_DISABLE_RECOVERY="true"
Run the commands below.
Raw
stty -F /dev/ttyS1 speed 9600
grub2-mkconfig -o /boot/grub2/grub.cfg
systemctl start getty@ttyS1