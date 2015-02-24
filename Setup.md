Steps:
* Download the repo
* On linux, run `sudo apt-get install nodejs-legacy mongo npm`
* On mac:
* * run `brew install mongo grunt grunt-cli bower`
* * Also, download and install nodejs
* Run `npm install`
* Run `npm install -g bower grunt`
* In a separate shell run `mongos`
* Run `grunt serve`
* * On mac, you can add an alias to your .bash_profile alias `afs="osascript -e 'tell app "\""Terminal"\""' -e 'do script "\""mongos"\""' -e 'end tell' && grunt serve"` then run afs to start mongo and grunt