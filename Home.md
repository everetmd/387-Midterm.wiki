387-Midterm wiki


For my midterm I interfaced a Arduino Zero with a MPU6050 accelerometer/gyro from sparkfun. First I had to get the chip to talk to the board. Once that was done I used a processing sketch to display the data with shapes that move around when you move the chip. For this I used the MPU6050 library made by Jeff Rowberg ([his github] (https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050)), the wire library in Arduino, and the base processing sketch from [here] (http://diyhacking.com/arduino-mpu-6050-imu-sensor-tutorial/).