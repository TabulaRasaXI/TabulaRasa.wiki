https://drive.google.com/file/d/1e9lRz2iQoddvwyshOQpvrqgZHCPoqvcG/view?usp=sharing
****
# Installation instructions
* Download installer.exe, and data.pak. 
* Run installer.exe, install in whatever directory you prefer. 
* Configs should be set already, run Windower/Ashita and play! 

****
# Installation update 7/20/2022
Additional steps are required to properly install XI for Tabula Rasa until an installer update can be patched in.

### After performing the initial install steps and logging into the game for the first time, you will likely see this screen: 
<img src="https://user-images.githubusercontent.com/14808841/182954951-b095c951-8ba4-4ad7-ba1e-cf525a53d2f9.png" alt="Install error" width="750" height="450"/>

### In order to fix this we need to delete a file in one our directories and run a file repair. Follow the steps below to complete the installation and login to Tabula Rasa!
****

### First delete the file at C:\YourInstallDirectory\Final Fantasy XI\PlayOnline\SquareEnix\FINAL FANTASY XI\ROM\0\0.dat
Note: Do not delete the entire "0" folder -- just delete the 0.dat file.

![zero-dat-image](https://user-images.githubusercontent.com/14808841/182955590-562fe93d-f201-42f5-b589-8def334072b2.png)


### After you delete the 0.dat file, open pol.exe from your PlayOnlineViewer folder and select "Check files".
![check-files](https://user-images.githubusercontent.com/14808841/182955617-402f0023-d750-4310-8c60-577f14eecddf.png)


### Be sure to select FinalFantasyXI before you check files. It defaults to PlayOnline Viewer. Run "Check files" after selecting Final Fantasy XI. It should only take a few moments.
![switch-to-xi](https://user-images.githubusercontent.com/14808841/182955631-03729057-2058-4bd2-9981-efdb8a8208cd.png)


### After "Check files" runs, a prompt will appear asking if you'd like to file repair -- you do! Select File repair and let it complete. It happens pretty quick.
![file-repair](https://user-images.githubusercontent.com/14808841/182955638-492c0850-df4d-479f-b788-2af4610eb6f5.png)


### And you are done! Enjoy Tabula Rasa :)


****
If you already have a retail updated game client and windowers/ashita installed. You can connect to the game server at game.tabularasaxi.com
****

If you would like to switch between servers you are playing on, you can download the switcher.bat and run it from within the \PlayOnline\SquareEnix\ directory of the server you want to play on.