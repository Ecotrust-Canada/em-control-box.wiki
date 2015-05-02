
The screenshot above shows a fully functional system. Notice all sensor boxes are green and double check all the information such as time/date and GPS location are correct and PSI and HD disk space are at an expected value. 

## Data writing to OS drive.
Check to see if a hard drive is installed. If not then a new hard drive must be installed using the em format command (em format /dev/sdb/ disk number). If a drive is present turn off the box, fully remove the HDD and replace it then turn the box back on. Once the box has rebooted check the main user screen to ensure data is written to the removable drive.
If removing and replacing the drive does not work then swap the HDD. If this does not work check the internal connections between the HDD caddy and motherboard. 
 
## Blank screen or unclear picture.
Ensure VGA cable is fixed securely at back of control box and screen. If no change there is also a short VGA cable internally within the control box which should be checked.
Test if it is the monitor at fault by either connecting a different monitor to the control box, or trying a different connection into the monitor.

## Camera screen blue/frozen
Ensure there is power to the Ethernet switch and lights can be seen next to all cables in/out of the switch. If all lights are present and correct use the keyboard command Ctrl-Alt-Del to refresh the user screen.  If lights are missing check the cable and connections into the cameras to ensure the cable isn’t broken or pinched and the camera is connected securely, a cable tester could be used if available.
If all connections and cable are fine then try the command ping then the cameras IP address (eg ping 1.1.1.1) which will list what data is being received from the camera.
If no data is being received try connecting a different camera to check if it is an internal camera error.  

## PSI user interface red or saying no/low connection.
Ensure the connection into the control box is good and the wires are correctly inserted into the connector plug.
If possible test the voltage being produced by the sensor into the box using a multi-meter. Testing between the sensor cable to a ground should produce a reading of around 1v (between 0.8 -5v) if working correctly.
Check over wire to see if any joins or kinks may have broken the connection.  

## GPS user interface red or saying no GPS data.
Ensure the connection into the control box is good and the wires are correctly inserted into the connector plug.
Check the GPS unit for damage and judge if it has a good view of the sky.
Try connecting a different GPS if possible to test before re-wiring or replacing the unit.
 
## RFID Scanner not scanning
Test with more than one chip to ensure the problem is with the scanner.
Ensure the connection into the control box is good and the wires are correctly inserted into the connector plug.
Check over wire to see if any joins or kinks may have broken the connection. If the scanner has been used for many years ensure it has not worn to the aerial or chip.  
 
## RFID scans show on screen but no noise.
Ensure the amp has power, on most amps a red light should be visible. Adjust the volume control and other settings to max.
Test the connections from the amp to the control box are plugged securely. Ensure the speaker wire is connected and shows no sign of corrosion.
View the horn to make sure it is not damaged. 
