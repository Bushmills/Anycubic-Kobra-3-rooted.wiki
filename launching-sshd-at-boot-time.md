System init, when reaching the end of starting the system, checks for presence of a script outside the squashfs file, and executes it when found. This is a convenient place to hook up own actions.

Name and location of the script is /userdata/app/gk/start.sh

I have added code to the script which checks for presence of a specific thumbdrive, then mounts it, if found, and additional startup scripts executed from this thumbdrive, if existing. In addition does the thumbdrive serve to extend internal flash capacity for storing gcode files.

No lsblk executable exists, but a blkid does. Regrettably does this only appear to produce UUIDs of FAT formatted thumb drives. As the currently inserted thumbdrive is ext4 formatted, is it not visible to blkid, and properly identifying the drive using blkid is not an option. Therefore, for now I only check for presence of a device file corresponding to the partition of the thumbdrive, and a more reliable method is needed.

This currently looks like this, as addition to the end of /userdata/app/gk/start.sh:


`> # 2024jul1 ls custom`  
`> mp="/mnt/udisk"`  
`>`  
`> # part="$(blkid | awk '/6d0bd8cd-05da-4596-b1ba-ae4a2b067871/ { print $1 }')"	# my thumbdrive present?`  
`> [ -b /dev/sda1 ] && part="/dev/sda1:"`  
`>`  
`> if [ -n "$part" ]; then`  
`>    mount "${part%:}" "$mp"`  
`>    if [ -x "$mp/userinit.sh" ]; then`  
`>       cd "$mp"`  
`>       ./userinit.sh`  
`>    fi`  
`> fi`  
