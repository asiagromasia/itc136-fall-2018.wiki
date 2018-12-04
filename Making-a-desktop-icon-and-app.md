This project requires three files, all of which may be found in this repository:

  - An image file to serve as the desktop icon.  Here we're using orchid.jpg.(Downloaded file to VM Desktop, resized and moved(dragged) to repo)
  - An executable file to launch the script.  Here we're using stats.desktop.(copy from instructor and adjusted Icon path-which could be found by clicking right click n properties on picture)
 - A bash script file.  Here we're using stats.sh.(wrote a script and copy it to newly created a file in repo)
To run this on a Linux system, place orchid.jpg and stats.desktop in the Desktop directory. To do that got to vm cd ~/Desktop, clone url from github(it will download all repo), cd to ITC-136...(newfile-repo name), ls, cp stats.desktop Desktop)  and place stats.sh in the directory /usr/local/bin (cp stats.sh /usr/local/bin). 
 Note that stats.desktop must have the permissions of an executable file, so run the command

chmod +x stats.desktop

to turn on the executable bit for all users.

Once these steps have been done, users will see the script's icon on their desktop.  Double-clicking it will launch the script in a new terminal window.