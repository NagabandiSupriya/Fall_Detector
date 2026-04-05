🧠 Fall Detection System using MPU6050 & STM32

A real-time fall detection system built using STM32 microcontroller and the MPU6050 accelerometer & gyroscope sensor. The system detects sudden falls by analyzing motion data such as acceleration and orientation changes.

🚀 Features

📡 Real-time motion sensing using MPU6050

⚙️ Embedded C implementation on STM32

📉 Detects sudden acceleration & tilt changes

⚡ Fast and efficient processing (low power)

🔔 Fall detection alert (buzzer / LED / serial output)

🔌 Suitable for wearable applications

🛠️ Hardware Components

🧩 STM32 Microcontroller (e.g., STM32F429ZIT6)

📟 MPU6050 (Accelerometer + Gyroscope)

🔔 Buzzer / LED (for alert)

🔌 Power Supply

🔗 Connecting wires & breadboard

💻 Software & Tools

C Programming (Embedded C)

STM32CubeIDE 

I2C Communication Protocol

MPU6050 Driver Libraries

📂 Project Structure

Fall_Detector/

│── Core/

│   ├── Src/            # Main source files

│   ├── Inc/            # Header files

│── Drivers/            # STM32 HAL drivers

│── MPU6050/            # Sensor interface code

│── main.c              # Main program

│── stm32_config/       # Configuration files

⚙️ How It Works

📡 MPU6050 continuously measures:

Acceleration (X, Y, Z)

Angular velocity

📊 STM32 reads sensor data via I2C communication

🧮 System calculates:

Total acceleration magnitude

Sudden tilt/orientation change

⚠️ If values exceed threshold:

→ Fall detected

🔔 Alert is triggered:

LED ON / Serial message

▶️ Build & Run

Open project in STM32CubeIDE 

Compile the code

Flash to STM32 board

Connect MPU6050 via I2C

Run and monitor output

📊 Applications

👵 Elderly fall detection wearable devices

🏥 Patient monitoring systems

🏃 Fitness & activity tracking

🏠 Smart healthcare systems

📈 Future Improvements

📱 GSM module for SMS alerts

📡 IoT integration (send data to cloud)

📊 AI-based fall classification

🔋 Battery optimization for wearables
