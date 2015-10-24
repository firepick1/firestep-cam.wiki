### Prerequisites
You must have:

* git
* A Linux operating system

This code has been tested on:

 STATUS  | System | Notes
 :--:   | :---  | :---
 OK     | Ubuntu 14.04.2 LTS (trusty) | ...
 OK     | Raspberry Pi 2 Model B (jessie) | Overclock for even better speed
 n/a    | ~~Raspberry Pi (jessie)~~ | BLOCKED: node vs. nodejs, npm install serialport 

### Installation 
Open up a console window in an empty directory of your choice (your home directory is fine). 
Note that installation may take up to 30m on a Raspberry Pi (have you considered a Raspberry Pi 2?):

```bash
git clone https://github.com/firepick1/firestep-cam
cd firestep-cam
scripts/install.sh
```

### Run
Launch the `nodejs` web server:

```bash
node js/server.js
```

Open up a browser to see the *firestep-cam* web page:

* [http://raspberrypi:8080/](http://raspberrypi:8080/)
* [http://raspberrypi:8080/firestep/model](http://raspberrypi:8080/firestep/model)

### FAQ

* **Why port 8080?** The standard HTTP port 80 is below 1024 and normally off-limits to normal users.
There are many solutions to this problem. The ugliest (because root should never run a web server) is to do this:

```bash
sudo node js/server.js
```
