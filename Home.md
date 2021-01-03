# Geek's log
Hi, here is the changes so far.

### 2020/12/31 - Long Time without an update but here goes a quick list
 - Upgrade Version to 2020.12.1
 - Add Xiaomi BLE Devices for Temp Monotoring 
 - Refactor LoveLace with help of HACS and some custom cards
 - Add Xiaomi STYJ02YM Vaccum
 - Change the Docker Compose to have access to HOST 
 - Add a Reverse Proxy as Container to Expose it on the network behind the Traefik

### 2018/12/06 - Bulk update of multiple stuff
 - Add Device Tracker via MQTT
 - Reconfigure MQTT topics on Sonoff Cabinet Lights
 - Add Sonoff for Christmas Light
 - Add IPMA Weather Forecast
 - Add a Yeelight on Nursery
 - Add a Yeelight on Office
 - Add a NodeMCU on Office
 - Add Scenes (Work/Game/Romantic)
 - Configure Office TV Script (Turn off and On)
 - Configure Office TV Card
 - Move Some automations for Node-Red
------------------------
### 2018/04/14 - No Changes on the HA, but a revolution on the Infrastructure
 - Prepared an Old-"ish" PC to act as Server (for all network)
 - Run Docker as Swarm
 - Reconfigure the keys
------------------------
### 2018/03/23 - Add Camera to Nursery
 - Restructure some Components
 - Put HA in Docker Container
------------------------

### 2018/03/14 - Add Camera to Nursery
 - Add Camera
 - Install FFMpeg
![Home](https://raw.githubusercontent.com/ptorrezao/homeassistant/1c29c92bc0a65ad937f0e996bdf9a490fa38c2c0/docs/20180314_Nursery.jpg)
------------------------
### 2018/02/24 - Add Sonoff Basic on DeskLight
 - Edit Automation
	- Sleep and Shutdown call the service turn off for group
 - Add Sonoff to FloorPlan
------------------------
### 2018/02/20 - Add Automations

 - Add Automation
	- Turn On Ceiling Light will turn on the leds
	- Turn Off Ceiling Light will turn off the leds
------------------------

### 2018/02/14 - Add Arilux LC01 Module/Add Automations
![Home](https://github.com/ptorrezao/homeassistant/blob/1c29c92bc0a65ad937f0e996bdf9a490fa38c2c0/docs/20180214.gif?raw=true)

UI Changes on following card:

 - Add Arilux LC01 Module
 - FloorPlan
	- Add Arilux LC01 Module
 - Add Automations based on the hour to let you know if you're late (Red = Late, Yellow = Caution, Green = You have time)
------------------------
### 2018/02/03 - Work Arround for TV/Shutdown Script

UI Changes on following card:

 - Add Work Arround to Fix the TV issue (Toggle Button IR Command)
 - FloorPlan
	- Add Ceiling Ligt
	- Add Hisense TV
 - Add Ping Sensor to Find if the ChromeCast is on (Powered Via USB from the TV, so if the TV is off so the chrome cast)
------------------------

### 2018/01/31 - Cleanup/Ceiling Light/Broadlink/Automations

UI Changes on following card:

 - Better Folder structure
 - Add MQTT Ceiling Light (TASMOTA)
 - Add Broadlink Mini
 - Add Automations for:
    - Shutdown
	- Reset the SleepMode @7AM
	- Trigger SleepMode Scripts
------------------------
### 2017/12/27 - Automations/Radio/

UI Changes on following card:

 - Add Radio to be heared on Google Home
 - Add Automations for:
    - Work
	- Reset the SleepMode @7AM
	- Trigger SleepMode Scripts
 - Add Scripts for:
    - Shutdown every system
-----------------------

### 2017/12/27 - Google Home/Home PC
UI Changes on following card:

 - Add Google Home
 - Enable HomePC detection
 - Changes on the FloorPlan
-----------------------

### 2017/12/13 - UI Changes	

UI Changes on following card:

 - Wifi Card - Size of PNG
 - Zones - Recoloring to match RedTheme
 - Zones - Add Printer to FloorPlan
 - Zones - Add Home Pc To FloorPlan
-----------------------

### 2017/12/12 - [Guest Wifi Card]

-----------------------
 
### 2017/12/11 - [Refactor Tabs]

Tabs were refactored

 - Home Tab (Family Presence, FloorPlan)
 - Living Room (empty for now)
 - Office Tab (External IP address, Presence of Pedro , Work Laptop& PS4)
 - Beddroom Tab (contains 2 empty cards (Suite and Quarto)
 - Kitchen (empty for now)
 - Configurations (Floorplan, All Devices, All Automations, All Scripts, All Switches)
-----------------------
### 2017/12/10 - Initial Configuration

 - Floorplan Custom Panel 
 - Office Tab (External IP address, Presence of Pedro &  Work Laptop)
 - Home Tab (Family Presence, PS4 Device Status, Office Card, Floorplan)

-----------------------
### Redacted Elements
>  Files:
>  
>  \www\custom_ui\state-card-guestwifi.html -> Wifi Guest Card
>
>  Images:
>  
>  \www\devices\*
>  
>  \www\devicetracker\*
