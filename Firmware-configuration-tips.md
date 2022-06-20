## <a name="netdata_sqm_char"></a>Netdata SQM char

You can edit the github repo file to include your configuration in the build, or edit the file directly on your router once the firmware is installed.

- GitHub file: *configs/files/etc/netdata/charts.d/sqm.conf*
- Router file: */etc/netdata/charts.d/sqm.conf*

edit it to specify your WAN interface (my example is shown below):
```
declare -a sqm_ifc=("eth0" "wan.20")
```
These necessary packages are included by default: *bash, coreutils-timeout, curl, netdata*; these files are added with default values:
```
https://github.com/ferboiar/wrt32x/blob/linksys/configs/files/etc/netdata/charts.d.conf 
https://github.com/ferboiar/wrt32x/blob/linksys/configs/files/etc/netdata/charts.d/sqm.conf
https://github.com/ferboiar/wrt32x/blob/linksys/configs/files/usr/lib/netdata/charts.d/sqm.chart.sh
```
and edited https://github.com/ferboiar/wrt32x/blob/linksys/configs/files/etc/netdata/netdata.conf changing "charts.d" to "yes"
