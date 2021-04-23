Welcome to the final-project-armando-jp wiki!

# Running the project # 
1. Clone [this repo](https://github.com/cu-ecen-5013/final-project-armando-jp)
2. `cd` into **final-project-armando-jp**
3. Run`git submodule update --init --recursive`
4. Run `build-bbb.sh`
5. Insert a micro-SD card into the PC
6. Run `dmesg` to determine micro-SD card letter (i.e sdb)
7. Run `flashsd.sh`
8. Remove micro-SD card from PC and insert into beaglebone black.
9. Connect ethernet cable between beaglebone black and PC.
10. Insert LED cathode into position 45 of the P9 header. 
11. Insert the anode LED into position 27 if the P9 header.
12. Configure ethernet port on PC side if necessary. [(instructions)](https://github.com/cu-ecen-5013/final-project-armando-jp/wiki/Setting-Up-the-BBB-and-PC-Network)
12. Run `runclient.sh 192.168.3.80`
