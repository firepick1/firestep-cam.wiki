### Prerequisites
You must have:

* git
* A Linux operating system

### Installation 
Open up a console window in the directory of your choice. Note that installation
may take up to 20m on a Raspberry Pi:

```bash
git clone https://github.com/firepick1/firestep-cam
cd firestep-cam
scripts/install.sh
```

### Run
Launch the `nodejs` web server:

```bash
node js/server/js
```

Open up a browser to see FireStep:

http://raspberrypi:8080/

