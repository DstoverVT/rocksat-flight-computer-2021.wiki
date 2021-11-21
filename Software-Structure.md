**I. Software Structure**  
[Sensor Code Hyperlink](https://code.vt.edu/space_at_vt/rocksat-x/rocksat2021/adsb_payload/-/tree/main/msp432_flight_computer/MSP432_sensors_software/SensorFlightControllerMain)  
Top-down view of RockSat 2021 sensors software, written in C++  
- **(Top-level) SensorFlightControllerMain.ino**: Main program written in Arduino/Energia language (basically C++) that is executed by the microcontroller  
  -  **DataConfig.h and DataConfig.cpp**: Used to allow user to configure where the program should output sensor data (Serial monitor and SD card) and for which sensors
  - **AccelLib.h and AccelLib.cpp**: Handles data collection, storage, and printing of ADXL377 Accelerometer acceleration readings 
  - **BarometerLib.h and BarometerLib.cpp**: Handles data collection, storage, and printing of BMP388 Barometer pressure, temperature, and altitude readings 
    - Written on top of open-source BMP388 library **(BMP388_DEV.h)**
  - **IMULib.h and IMULib.cpp**: Handles data collection, storage, and printing of ICM-20948 IMU acceleration, gyroscope, temperature, and magnetometer readings 
    - Written on top of Sparkfun ICM-20948 library **(ICM_20948.h)**
  - **SDLib.h and SDLib.cpp**: Handles creation of sensor data file for SD card, as well as access to Arduino SD library
    - Written on top of Arduino SD library **(SD.h)**  

**II. Software Flowchart**
![image](https://user-images.githubusercontent.com/53241758/142746310-1709bcfb-a865-470a-aeb1-b9af9e39618b.png)

**III. Sensor Software Libraries Used**  
| **Component** | **Library Used** | **Example Code Adapted** |  
| ----------- | ----------- | ----------- |
| IMU: ICM-20948 | [IMU Library](https://github.com/sparkfun/SparkFun_ICM-20948_ArduinoLibrary) | [IMU Example Code](https://github.com/sparkfun/SparkFun_ICM-20948_ArduinoLibrary/blob/master/examples/Arduino/Example2_Advanced/Example2_Advanced.ino) |
| Barometer: BMP388 | [BMP Library](https://github.com/MartinL1/BMP388_DEV) | [BMP Example Code](https://github.com/MartinL1/BMP388_DEV/blob/master/examples/BMP388_I2C_Normal/BMP388_I2C_Normal.ino) | 
| Accelerometer: ADXL377 | N/A | [ADXL Example Code](https://learn.adafruit.com/adafruit-analog-accelerometer-breakouts/calibration-and-programming) |
| MicroSD card reader | [SD Library](https://github.com/energia/Energia/tree/master/libraries/SD) | [SD Example Code](https://www.circuitbasics.com/writing-data-to-files-on-an-sd-card-on-arduino/) |