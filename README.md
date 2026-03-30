#  Real-Time Temperature & Humidity Monitoring using STM32

This project demonstrates a real-time embedded system that measures Temperature and Humidity using the DHT11 sensor and displays the values on an LCD using the STM32F429ZIT6 microcontroller.


##  Features
- 🌡️ Real-time Temperature monitoring
- 💧 Real-time Humidity monitoring
- 📟 LCD display using HAL drivers
- 🔁 Continuous data update
- ⏱️ Accurate timing for DHT11 communication


## Hardware Requirements
- STM32F429ZIT6 Development Board
- DHT11 Temperature & Humidity Sensor
- 16x2 LCD Display (or compatible)
- Connecting wires
- Breadboard (optional)


## Software Requirements
- STM32CubeIDE
- Embedded C
- STM32 HAL Libraries


##  Project Workflow
1. Initialize STM32 using CubeMX
2. Configure GPIO for DHT11 and LCD
3. Implement DHT11 driver (single-wire protocol)
4. Integrate LCD driver using HAL
5. Read sensor data with proper timing
6. Display Temperature and Humidity on LCD

##  Output
- Displays:
  - Temperature 
  - Humidity
- Values update continuously based on environmental changes


## Key Learnings
- Handling precise timing constraints for DHT11
- Interfacing sensors using single-wire communication
- Integrating multiple modules (Sensor + LCD)
- Real-time data visualization in embedded systems
