Welcome to the moodle-update-script wiki!


## Script for Moodle install
```bash
wget https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/Moodle37install.sh
chmod u+x Moodle37install.sh

./Moodle37install.sh
 ```
 wget -O - https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/Moodle37install.sh | sudo bash
 
```bash
wget https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/Moodle35install.sh
chmod u+x Moodle35install.sh

./Moodle35install.sh
 ```

## Script for Debian/Ubuntu Update
```bash
wget https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/DebianSystemConfig.sh -O DebianSystemConfig.sh
chmod u+x DebianSystemConfig.sh

 ./DebianSystemConfig.sh | tee DebianSystemConfig.log
 ```


```bash
 wget -O - https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/Moodle37update.sh | sudo bash
 ```
 
 ```bash
wget https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/Moodle35update.sh -O Moodle35update.sh
chmod u+x Moodle35update.sh

./Moodle35update.sh | tee Moodle35update.log
```
 
  ```bash
wget https://raw.githubusercontent.com/AdrianoRuseler/moodle-update-script/master/Moodle35updategit.sh -O Moodle35updategit.sh
chmod u+x Moodle35updategit.sh

./Moodle35updategit.sh | tee Moodle35updategit.log
```

