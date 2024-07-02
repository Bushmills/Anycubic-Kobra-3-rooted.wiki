System init, when reaching the end of starting the system, checks for presence of a script outside the squashfs file, and executes it when found. This is a convenient place to hook up own actions.

Name and location of the script is /userdata/app/gk/start.sh

I have added code to the script which checks for presence of a specific thumbdrive, then mounts it, if found, and additional startup scripts executed from this thumbdrive, if existing. In addition does the thumbdrive serve to extend internal flash capacity for storing gcode files.
 