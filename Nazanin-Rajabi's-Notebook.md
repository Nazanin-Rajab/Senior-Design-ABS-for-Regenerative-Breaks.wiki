# Project Information

### Nazanin Rajabi - CompE
Email: nrajabi3@gatech.edu

Phone: 6787641503

### Project Name: ABS for Regenerative Breaks 

### Team Members: 
- Asil Poyraz Yongaci EE [ayongaci3@gatech.edu][765-746-9856]
- Connor Ciesielski EE [cciesielski3@gatech.edu][803-431-9390]
- Kyle Kamani EE [kkamani6@gatech.edu][301-256-8743]
- Shanmathi Selvamurugan CmpE [sselvamurugan6@gatech.edu][669-350-8834]
- Kenny Dang CmpE [kdang64@gatech.edu][229-921-2625]

---

# Project Log  

## 1/29/2025  - CompE and Meeting with Advisor 
### Goal:  
- Finding the Right Microcontroller  

We met up at Hive to look at different microcontrollers. We were specifically searching for an **Arduino Nano ESP32**, but Hive didn’t have one in stock.  

Next, we stopped by the **Senior Design Lab**, where we found an **ESP32-C6-DevKitC-1**. This board is equipped with **BLE**, which is necessary for our wireless data transmission.  

We attempted to use **Arduino IDE** to connect the ESP32 to my computer, but it was **not detected**. Even after installing the necessary libraries (`esp32` and `ArduinoBLE`), the software couldn't upload code to the board.  

Later that day, we discussed the issue with our advisor and decided to try **PlatformIO** (VS Code extension) since Arduino IDE can sometimes be unreliable.  

---

## 2/1/2025 - CompE Meeting
### Goal:  
- Setting up PlatformIO  

We quickly realized that the reason that ESP32 was not being dedicated was because it needed a driver to be installed on the laptop, the driver is CP210x USB to UART Bridge VCP Drivers. 

After installing the driver, Arduino IDE was able to detect and connect to ESP32. We tried a basic blinking test that Arduino IDE had available in Examples, and it worked successfully. 

### Next Steps:  
- Creating the BLE connection and attempting to connect to our phones and laptop. 

---

## 2/3/2025 - CompE Meeting
### Goal:  
- Getting started with BLE  
- Connecting our phone to ESP32  
- Testing data transfer  

We wrote a simple BLE advertising code, and attempted to connect to it via NRF Connect on our iPhone, but for some reason it was not showing up.

We were in the library when we attempted to do this, so a lot of other devices were showing, but when later I tried it at home, I was able to successfully establish a connection. So, the reason that we couldn't find it was because we were in an environment with so many other BLE signals around us. 

### Next Steps: 
- Write a code to write/read from our iPhone to ESP32
- Connect the ESP32 through BLE to PC

---

## 2/12/2025 - CompE Meeting
### Goal:  
- Implement read/write functionality from phone to PC  

Our **CompEs team** met to develop read/write functionality for the ESP32.  

#### Challenges:  
- The ESP32 was **not successfully transferring data** to the PC.  
- We could connect our phone to ESP32 using **NRF Connect** and write `unsignedInt` or `ByteArray`, but **nothing appeared** in the **Serial Monitor** window.  
- We suspected that my laptop needed to detect ESP32 via **BLE**, so we tested multiple apps like **Bluetooth LE Explorer** and a custom **Python script**—but ESP32 was not detected.  

#### Conclusion:  
- We were unsure if the problem was due to **ESP32 hardware** or **code issues**.  
- Decided to **reach out to Linda Wills** for further debugging.  

---

## 2/16/2025
### Findings:  
After more debugging, I discovered the issue:  
- The **Serial Monitor wasn’t showing data** because we needed to enable:  
  **`Tools -> USB CDC On Boot`**  

Now, the serial monitor displays output, but the received values appear in **ASCII format** instead of raw numbers.  
For example, sending an **unsignedInt 112** from my phone resulted in **"p"** in Serial Monitor.  

### Fix:  
I modified the `onWrite` function to display values as both ASCII and numeric formats:  

```cpp
class MyBLECallbacks : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic *pCharacteristic) override {
    String value = pCharacteristic->getValue();
    if (value.length() > 0) {
      Serial.print("BLE Received (as ASCII): ");
      Serial.println(value);
      Serial.print("BLE Received (as numbers): ");
      for (int i = 0; i < value.length(); i++) {
        Serial.print((uint8_t)value[i]);
        Serial.print(" ");
      }
      Serial.println();
    }
  }
};
```

---

## 2/18/2025 - CompE Meeting
### Goal:  
- Make accelerometer read data and transmit it wirelessly  
- Measure **packet loss**  (didn't have time to do)
- Measure **delay and ESP32 data polling rate**  (didn't have time to do)

### **Accelerometer Data Collection**  
We were able to get the **ESP32 to read acceleration and angular velocity** from the accelerometer using the following code:

```cpp
#include "ICM_20948.h"

#define SERIAL_PORT Serial
#define WIRE_PORT Wire
#define SDA_PIN 21
#define SCL_PIN 22
#define I2C_SPEED 100000

ICM_20948_I2C myICM;

void setup() {
  SERIAL_PORT.begin(115200);
  while (!SERIAL_PORT) { }
  WIRE_PORT.begin(SDA_PIN, SCL_PIN);
  WIRE_PORT.setClock(I2C_SPEED);

  SERIAL_PORT.println("Initializing IMU...");

  if (myICM.begin(WIRE_PORT, 0x69) != ICM_20948_Stat_Ok) {
    SERIAL_PORT.println("IMU not detected at 0x69, trying 0x68...");
    if (myICM.begin(WIRE_PORT, 0x68) != ICM_20948_Stat_Ok) {
      SERIAL_PORT.println("IMU not detected at 0x68 either. Check wiring.");
    } else {
      SERIAL_PORT.println("IMU initialization successful at 0x68!");
    }
  } else {
    SERIAL_PORT.println("IMU initialization successful at 0x69!");
  }
}

void loop() {
  if (myICM.dataReady()) {
    myICM.getAGMT();
    printScaledAGMT(&myICM);
    delay(500);
  } else {
    SERIAL_PORT.println("Waiting for data");
    delay(500);
  }
}

#ifdef USE_SPI
void printScaledAGMT(ICM_20948_SPI *sensor)
#else
void printScaledAGMT(ICM_20948_I2C *sensor)
#endif
{
  SERIAL_PORT.print("Scaled. Acc (mg) [ ");
  SERIAL_PORT.print(sensor->accX(), 5);
  SERIAL_PORT.print(", ");
  SERIAL_PORT.print(sensor->accY(), 5);
  SERIAL_PORT.print(", ");
  SERIAL_PORT.print(sensor->accZ(), 5);
  SERIAL_PORT.print(" ], Gyr (DPS) [ ");
  SERIAL_PORT.print(sensor->gyrX(), 5);
  SERIAL_PORT.print(", ");
  SERIAL_PORT.print(sensor->gyrY(), 5);
  SERIAL_PORT.print(", ");
  SERIAL_PORT.print(sensor->gyrZ(), 5);
  SERIAL_PORT.print(" ]\n");
}

void printRawAGMT(ICM_20948_AGMT_t agmt)
{
  SERIAL_PORT.print("RAW. Acc [ ");
  printPaddedInt16b(agmt.acc.axes.x);
  SERIAL_PORT.print(", ");
  printPaddedInt16b(agmt.acc.axes.y);
  SERIAL_PORT.print(", ");
  printPaddedInt16b(agmt.acc.axes.z);
  SERIAL_PORT.print(" ], Gyr [ ");
  printPaddedInt16b(agmt.gyr.axes.x);
  SERIAL_PORT.print(", ");
  printPaddedInt16b(agmt.gyr.axes.y);
  SERIAL_PORT.print(", ");
  printPaddedInt16b(agmt.gyr.axes.z);
  SERIAL_PORT.println();
}

void printPaddedInt16b(int16_t val)
{
  if (val > 0)
  {
    SERIAL_PORT.print(" ");
    if (val < 10000)
    {
      SERIAL_PORT.print("0");
    }
    if (val < 1000)
    {
      SERIAL_PORT.print("0");
    }
    if (val < 100)
    {
      SERIAL_PORT.print("0");
    }
    if (val < 10)
    {
      SERIAL_PORT.print("0");
    }
  }
  else
  {
    SERIAL_PORT.print("-");
    if (abs(val) < 10000)
    {
      SERIAL_PORT.print("0");
    }
    if (abs(val) < 1000)
    {
      SERIAL_PORT.print("0");
    }
    if (abs(val) < 100)
    {
      SERIAL_PORT.print("0");
    }
    if (abs(val) < 10)
    {
      SERIAL_PORT.print("0");
    }
  }
  SERIAL_PORT.print(abs(val));
}
```

### Observations & Findings

#### Accuracy of Data  
- The data collected **was not highly accurate**, but we believe this is expected based on the specifications of the sensor.  
- Further filtering or calibration may be required for more reliable readings.  

#### Delay Measurement  
- We measured the **time it takes** for data to be sent from the **phone to ESP32** and then displayed on the **Serial Monitor**.  
- The transmission **appeared to be almost instant**, indicating minimal delay.  
- We may perform more precise timing tests later to quantify the exact latency.

### Next Steps  
1. **Meeting with one of the EE members** to gain insight into the **motor, speed, and brake sensors**.  
2. **Getting started on a draft** for **speed and brake control** for the skateboard.  
3. **Creating the code** to compare the **speed sensor values** with the **accelerometer values** when slip happens, in order to implement the **ABS system**.  
4. **Figuring out how to connect the ESP32 to ESC**  
   - Check the **Useful Links** section in the **Teams channel**.  
   - Specifically, refer to **VESC UART Control** under **Libraries and Guides** on **VESC**.  

> **Note:** Steps **2 and 3 are ultimately the same code**, as we will be uploading one code file into the ESP32. However, they are separated here for clarity to better outline our next steps and goals.

---

## 2/24/2025  

### **Goal**  
- Establish a **BLE connection** between ESP32 and my computer.  
- Ensure **bidirectional communication** (read/write functionality).  

### **Findings & Challenges**  
- Initially, my **Python Bleak script** detected the **ESP32’s BLE name** but failed to detect the correct **service and characteristic UUIDs**.  
- Debugging the issue, I tested a **different ESP32 module** and was able to establish a **successful BLE connection**.  
- Once connected, my computer was able to **continuously communicate with ESP32**, enabling **both reading and writing** over BLE.  
- There is a small delay between when the connection happens on ESP32 and Python side. It seems like after finding the ESP32, it takes Python around 5 seconds to establish the connection and be able to receive or send data, while ESP32 can immediately establish connection and start sending data. I tested this by sending 10 His consecutively from ESP32 to Python after connection, without waiting 5s, it leads to package loss and half of the His don't even make it to the Python. 

### **Implemented Code**  
- The **ESP32 code** sets up a BLE server, allowing a computer (or another BLE device) to connect and exchange data.  
- The **Python Bleak script** runs on the computer and:  
  - Scans for nearby BLE devices.  
  - Connects to ESP32 based on the **device name**.  
  - Reads data from ESP32 and **listens for notifications**.  
  - Allows the user to **send messages** to ESP32, which appear on the **Serial Monitor**.  

---

### **ESP32 BLE Code Overview**  
- **Initializes the ESP32 as a BLE server** with a **custom service and characteristic**.  
- Uses **callbacks** to detect when a device **connects or disconnects**.  
- Allows **reading, writing, and notifying** data changes to connected devices.  
- The **onWrite function** reads incoming BLE messages and prints them to the **Serial Monitor**.  
- The ESP32 sends periodic notifications when new data is available.  

#### **ESP32 Code**
```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

#define DEVICE_NAME         "SkateABS"
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"

BLECharacteristic* pCharacteristic;
BLEAdvertising* pAdvertising = nullptr;
bool deviceConnected = false;  

class MyBLECallbacks : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic* pCharacteristic) override {
    String value = pCharacteristic->getValue();
    if (value.length() > 0) {
      Serial.print("BLE Received: ");
      Serial.println(value);
    }
  }
};

void setup() {
  Serial.begin(115200);
  BLEDevice::init(DEVICE_NAME);
  BLEServer* pServer = BLEDevice::createServer();
  BLEService* pService = pServer->createService(SERVICE_UUID);

  pCharacteristic = pService->createCharacteristic(
    CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_READ |
    BLECharacteristic::PROPERTY_WRITE |
    BLECharacteristic::PROPERTY_NOTIFY
  );
  
  pCharacteristic->setCallbacks(new MyBLECallbacks());
  pCharacteristic->addDescriptor(new BLE2902());
  pService->start();

  pAdvertising = pServer->getAdvertising();
  pAdvertising->addServiceUUID(SERVICE_UUID);
  pAdvertising->start();

  Serial.println("BLE Advertising started. Device is now discoverable as 'SkateABS'.");
}

void loop() {
  if (Serial.available()) {
    String input = Serial.readStringUntil('\n'); 
    input.trim();
    if (input.length() > 0) {
      Serial.print("Sending: ");
      Serial.println(input);
      pCharacteristic->setValue(input.c_str());
      pCharacteristic->notify();
    }
  }
  delay(10);
}
```

### Python Bleak Script Overview

- Scans for nearby BLE devices and connects to the ESP32 using its name.
- Retrieves and validates the correct BLE service and characteristic UUIDs.
- Reads initial values from ESP32 and listens for real-time notifications.
- Provides an interactive input loop, allowing the user to send messages to ESP32 via BLE.
- Implements error handling for cases where the connection fails or the characteristic is not found.

#### Python Bleak Code
```python
import asyncio
from bleak import BleakClient, BleakScanner

SERVICE_UUID = "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
CHARACTERISTIC_UUID = "beb5483e-36e1-4688-b7f5-ea07361b26a8"

def notification_handler(sender, data):
    """Callback for handling incoming notifications."""
    try:
        decoded = data.decode('utf-8')
    except UnicodeDecodeError:
        decoded = data.hex()
    print(f"\nNotification from {sender}: {decoded}")

async def get_user_input(prompt: str) -> str:
    """Asynchronously get user input without blocking the event loop."""
    return await asyncio.to_thread(input, prompt)

async def run():
    print("Scanning for BLE devices...")
    devices = await BleakScanner.discover()
    target = None

    for d in devices:
        print(f"Found device: {d.name}, {d.address}")
        if d.name and "SkateABS" in d.name:
            target = d
            break

    if target is None:
        print("Target device not found. Ensure it is advertising!")
        return

    print(f"Connecting to {target.address}...")
    async with BleakClient(target.address) as client:
        if not client.is_connected:
            print("Failed to connect!")
            return
        print("Connected!")

        await asyncio.sleep(2)
        await client.get_services()

        target_char = None
        for service in client.services:
            if service.uuid.lower() == SERVICE_UUID.lower():
                for char in service.characteristics:
                    if char.uuid.lower() == CHARACTERISTIC_UUID.lower():
                        target_char = char
                        break
                if target_char is not None:
                    break

        if target_char is None:
            print("Target characteristic not found! Check UUIDs or service discovery.")
            return
        else:
            print("Target characteristic found!")

        try:
            value = await client.read_gatt_char(CHARACTERISTIC_UUID)
            try:
                decoded_value = value.decode('utf-8')
            except UnicodeDecodeError:
                decoded_value = value.hex()
            print("Initial value:", decoded_value)
        except Exception as e:
            print("Error reading characteristic:", e)

        try:
            await client.start_notify(CHARACTERISTIC_UUID, notification_handler)
            print("Started notifications. Listening for updates...")
        except Exception as e:
            print("Error starting notifications:", e)

        while True:
            user_input = await get_user_input("Enter data to write (or 'exit' to quit): ")
            if user_input.lower() == 'exit':
                break
            try:
                await client.write_gatt_char(CHARACTERISTIC_UUID, user_input.encode('utf-8'))
                print("Wrote data:", user_input)
            except Exception as e:
                print("Error writing characteristic:", e)

        await client.stop_notify(CHARACTERISTIC_UUID)
        print("Stopped notifications.")

if __name__ == "__main__":
    asyncio.run(run())
```

### Next Steps

1. Work on the presentation, create a flowchart, and write our approach.
2. Get started with VEST.


---

## 3/5/2025 - CompE Meeting

### Goals  
- Filter and smooth out the **accelerometer data**  
- Identify the **next steps and tasks** needed for completion  

### Findings & Challenges  
To achieve more stable accelerometer and gyroscope readings, I implemented a **moving average filter** over the **10 most recent data points**. This significantly reduced noise, but a persistent **bias** remained in the acceleration data:  

- The **z-axis acceleration** consistently had a bias of **~1025 mg**, even when the sensor was completely stationary.  
- The **x and y axes** showed varying biases **depending on orientation and height from the ground**, making it difficult to determine a stable offset for calibration.  

#### Filtered Accelerometer Data (Averaged over 10 Samples)  

```markdown
22:40:34.807 -> Filtered Acc (mg): [-21.97266, 1.41602, 1024.95117]  <br>
22:40:35.511 -> Filtered Acc (mg): [-22.26563, 1.17188, 1024.12109]  <br>
22:40:36.224 -> Filtered Acc (mg): [-21.77734, 2.05078, 1024.41406]  <br>
22:40:36.929 -> Filtered Acc (mg): [-20.45898, 2.63672, 1024.65820]  <br>
22:40:37.624 -> Filtered Acc (mg): [-21.09375, 3.41797, 1025.48828]  <br>
22:40:38.314 -> Filtered Acc (mg): [-21.72852, 3.02734, 1025.53711]  <br>
22:40:39.018 -> Filtered Acc (mg): [-21.28906, 3.07617, 1024.75586]  <br>
22:40:39.753 -> Filtered Acc (mg): [-22.02148, 4.05273, 1024.16992]  <br>
22:40:40.451 -> Filtered Acc (mg): [-20.36133, 4.19922, 1024.36523]  
```

### Next Steps  
- **Figuring out the VESC**   
   - Assigned to Kenny
   - How it will connect to ESP32, especially wiring it 
   - Maybe potentially using the VESC as our ESP32 too 

- **Draft of remote, speed and braking control** 
   - Assigned to Shanmathi 

- **Taking a log of accelerometer data** 
   - Assigned to Nazanin

- **Figuring out what the bias is in acceleration values that accelerometer shows**  
   - Assigned to Nazanin

---

## 3/26/2025 - Full Team Meeting

### Goal:  
- Determine the **remaining tasks** and distribute them between team members  

### Tasks:  
1. **Establish UART connection** between **ESP32 and VESC**  
   - Assigned to:  Kenny
   - Goal is to enable real-time control and monitoring of motor parameters through UART serial communication.  

2. **Investigate the onboard IMU** integrated with the **VESC**  
   - Assigned to: 
   - If usable, this could replace or supplement the external accelerometer currently connected to ESP32.  

3. **Control both wheels using the VESC**  
   - Currently, we can control **both wheels using only one side of the VESC**, but need to **manually switch between wheels** on the CAN bus to send commands.  
   - Assigned to:   
   - Task: Look into whether it’s possible for the **ESP32/code** to control **both wheels simultaneously** through CAN messaging or other supported methods on the VESC. 
 
4. **Multiple Linear Regression graphs** 
   - Three inputs: PWM duty, PWM Amp, PWM Freq 
   - Two outputs, but two graphs: x axis braking distance, y axis lateral skew
   - Assigned to: Shanmathi 

---

## 4/2/2025 - Full Team Meeting

### Goal
- Establish the UART connection between the ESP32 and the VESC.

### Challenges
We experienced difficulties establishing a reliable UART connection between the VESC and ESP32. Although the UART link was confirmed, the ESP32 was not receiving any data (voltage, RPM, and current) from the VESC.

Several VescUart libraries were tested—including RollingGeko and SolidGeek—but none worked initially. I then discovered a discussion on Discord where peers had tackled similar issues. They shared their code and library choices for connecting the VESC to the ESP32 via UART. By adopting their approach—using the SolidGeek library in combination with the built-in HardwareSerial library—I was able to successfully receive data from the VESC.

I further refined the code to allow functionality for both requesting values and setting the current to control the wheel rotation from the ESP32. The updated code is now available in the GitHub repository under my branch.

### Wiring Notes: UART Connection
- **VESC:** Use any available UART port.  
- **ESP32 ↔ VESC Wiring:**
  - `TX (VESC)` → `RX (ESP32)` on **pin 16**
  - `RX (VESC)` → `TX (ESP32)` on **pin 17**
  - **Important:** Both devices must be connected to a **common ground** for communication to work properly.

### Next Steps & Task Assignments
1. **Integrate Code Modules:**  
   - **Task:** Combine the BLE, IMU, and VESC code into a unified codebase.  
   - **Assigned to:** Nazanin

2. **Evaluate IMU Functionality:**  
   - **Task:** Determine if the IMU functionality included in the VESC Tool is beneficial and, if so, integrate it effectively.  
   - **Assigned to:** Nazanin 

3. **System Testing:**  
   - **Task:** Conduct comprehensive tests on the brake and speed system to ensure proper operation, including validating data integrity and response times.  
   - **Assigned to:** Shanmathi

4. **Real-world Testing:**  
   - **Task:** Purchase cement bags to use as weights to imitate human weight for real-world testing. The cement bags need to be ordered from Lab and picked up.  
   - **Assigned to:** Asil and Kenny

---

## 4/5/2025

### Goal: 
- Integrate code modules
- Set up regenerative braking 

I was able to integrate all the code into one file, and also update the python bleak code. Now when the BLE connection is established, a menu will appear in the python terminal which gives the user the option to choose between seeing the value for voltage/rpm/motor current, set the current value, or set the value for regenerative braking. After user chooses the desired option, python sends the value to ESP32 and ESP32 communicates with VESC and sends the requested information back to python.

The updated codes are uploaded into the github repository under 'Nazanin' branch. 

📄 [ABS Pin Configuration (PDF)](https://github.gatech.edu/ayongaci3/Senior-Design-ABS-for-Regenerative-Breaks/blob/Nazanin/ABS_Pin%20Configuration%20.pdf?raw=true)

### Next Steps & Task Assignments
1. **Establish the second UART connection:**  
   - **Task:** Connect the second port of the VESC to ESP32 via UART, and send signals to both motors at the same time in order to control both wheels.  
   - **Assigned to:** Nazanin

2. **Evaluate IMU Functionality:**  
   - **Task:** Determine if the IMU functionality included in the VESC Tool is beneficial and, if so, integrate it effectively.  
   - **Assigned to:** Nazanin

3. **Review System Testing:**  
   - **Task:** Conduct comprehensive tests on the brake and speed system to ensure proper operation, including validating data integrity and response times. 
   - **Assigned to:** Shanmathi (implementation done)

---

## 4/8/2025 – Full Team Meeting

### Goal  
In this session, our primary objective was to integrate the second UART connection with the VESC so that both skateboard motors could be controlled independently, and to conduct a detailed review of our existing brake and speed-control implementation.

### Challenges  
During bench testing, a wiring fault caused the VESC to spark and fail, and that surge propagated back over USB and damaged the ESP32’s USB interface. To avoid significant project delays, we immediately sourced replacement units through the Senior Design Lab and secured a loaner ESP32.

### Next Steps & Assignments  
- **Control both motors via UART or CAN Bus**  
  Nazanin and the software team will evaluate whether to instantiate a second UART on the ESP32 or to route commands over CAN bus for improved reliability under high data rates.  

- **Evaluate VESC IMU functionality for possible external IMU replacement**  
  Nazanin will benchmark the onboard IMU’s sampling rate, noise floor, and latency against our slip-detection requirements, and recommend a more robust external sensor if necessary.  

- **Review system testing and validate performance**  
  Shanmathi will aggregate all motor-current, wheel-speed, and power-draw logs to verify that we meet our design performance targets and identify any outliers.  

- **3D print enclosure for VESC and ESP32**  
  Asil will draft CAD models for a ventilated, shock-resistant housing, iterate print settings, and deliver prototypes for fit and finish review.  

---

## 4/12/2025 – Testing and CAN Forwarding Transition

### Goal  
Ensure end-to-end dual-motor control by establishing the second UART link between the ESP32 and VESC modules.

### Findings  
We discovered the second motor had suffered internal damage and replaced it using spare skateboard parts. However, bench tests revealed that the ESP32 could not sustain two simultaneous high-speed UART streams. To work around this limitation, we integrated the [VESC-UART-CAN-Forward](https://github.com/GTU-Robotics-Club-2023/VESC-UART-CAN-Forward.git) bridge: commands on one UART are forwarded over CAN bus to the second VESC, restoring dual-motor control.

### Next Steps  
- **External ESP32 power**: Kyle will identify and test battery packs or voltage regulators that maintain a stable 5 V during BLE initialization.  
- **Skateboard ground testing**: The team will conduct live skid tests on concrete to capture real-world IMU and RPM/MPH data under braking.  
- **Measurement device**: Shanmathi will source a laser rangefinder or precise tape measure to quantify stopping distances accurately.  
- **Create protoboard for ESP32 + IMU**: Connor will assemble a solderless breadboard prototype to reduce wiring errors and improve mechanical robustness.  
- **Prepare presentation & poster**: The group will begin designing slides and poster layouts for the upcoming Expo, highlighting system architecture and preliminary results.

---

## 4/13/2025 – Power Supply Debugging

### Goal  
Develop a reliable external power solution for the ESP32 so that BLE can initialize independently of USB power.

### Challenges & Outcome  
Most single-cell battery packs sagged below the buck converter’s minimum input under load, causing voltage brownouts. By wiring two identical batteries in series, we provided enough headroom for the converter to deliver a steady 5 V rail. With this arrangement, the ESP32 now boots and advertises its BLE service reliably from the external pack.

### Next Steps  
1. Develop and test the ABS slip-detection and ramp-control algorithm in real skateboard trials.  
2. Prepare the skateboard for comprehensive ground testing, verifying braking performance and system stability.  
3. Polish the motor-control and BLE firmware, incorporating lessons from bench and field tests.

---

## 4/18/2025 – 4/21/2025 – External Power, Slip Detection & Expo Prep

### Goals
- Resolve ESP32 external power supply.
- Conduct first skateboard tests and develop slip detection.
- Final testing, data collection, and Expo preparation.

### Key Findings & Implementation
- **External Power (4/18):**  
  - Buck converter threshold issue solved by connecting two batteries in series.  
  - Stable 5 V supply enabled BLE on external battery.  
- **First Test & Slip Detection (4/19):**  
  - High-speed/braking (20 A/30 A) caused wheel slippage.  
  - IMU data too noisy; switched to monitoring RPM/MPH drop for slip.  
  - Logged RPM/MPH and identified clear drop at slip events.  

#### Slip Detection Algorithm 
  
```cpp
  bool detectSlip(float currentERPM) {
      float currentMPH = rpmToMPH(currentERPM);
      static float lastMPH = 0.0f;
      if (useBrake || brakeActive) {
          if (!slipDetected && (lastMPH - currentMPH) > 10.0f) {
              slipDetected = true;
              slipStatus = 1;
              String slipMsg = "SLIP DETECTED! " + String(lastMPH,2) + "→" + String(currentMPH,2) + " MPH";
              pCharacteristic->setValue(slipMsg);
              pCharacteristic->notify();
              lastMPH = currentMPH;
              return true;
          }
      }
      lastMPH = currentMPH;
      return false;
  }
```

#### Ramp Test Algorithm

```cpp
if (rampTestActive) {
    unsigned long now     = millis();
    unsigned long elapsed = now - rampStartTime;

    // 1) DRIVE PHASE
    if (elapsed < rampDuration) {
        currentActive    = true;
        useBrake         = false;
        brakeActive      = false;
        vesc1.setCurrent(rampMotorCurrent);
        vesc1.setCurrent(rampMotorCurrent, 2);

        if (!setBrake) {
            // schedule the one-time full brake
            setBrake         = true;
            slipStartTime    = now;
            slippageDetected = false;
            waitingForSlip   = false;
        }
    }
    // 2) FULL-BRAKE & WAIT-FOR-SLIP
    else {
        if (setBrake) {
            setBrake       = false;
            currentActive  = false;
            useBrake       = true;
            brakeActive    = true;
            vesc1.setBrakeCurrent(rampEndBrakeCurrent);
            vesc1.setBrakeCurrent(rampEndBrakeCurrent, 2);
            waitingForSlip = true;
        }

        if (waitingForSlip && !slippageDetected) {
            vesc1.setBrakeCurrent(rampEndBrakeCurrent);
            vesc1.setBrakeCurrent(rampEndBrakeCurrent, 2);
            float rpm = vesc1.data.rpm;
            if (detectSlip(rpm)) {
                slippageDetected = true;
                waitingForSlip   = false;
                useBrake         = false;  // start ramp-up next
                slipStartTime    = now;
                Serial.println("→ Slip detected, beginning 4-step ramp");
            }
        }

        // 3) 4-STEP RAMP
        if (slippageDetected) {
            unsigned long intoRamp = now - slipStartTime;
            if (intoRamp > rampUpTime) intoRamp = rampUpTime;

            float quarter = rampUpTime / 4.0f;
            float step    = (rampEndBrakeCurrent - rampStartBrakeCurrent) / 4.0f;
            float curBr;

            if (intoRamp < quarter)           curBr = rampStartBrakeCurrent;
            else if (intoRamp < 2*quarter)    curBr = rampStartBrakeCurrent + step;
            else if (intoRamp < 3*quarter)    curBr = rampStartBrakeCurrent + 2*step;
            else if (intoRamp < 4*quarter)    curBr = rampStartBrakeCurrent + 3*step;
            else                               curBr = rampEndBrakeCurrent;

            vesc1.setBrakeCurrent(curBr);
            vesc1.setBrakeCurrent(curBr, 2);
        }
    }
}
```

**Description:**  
1. **Drive Phase:** For the first `rampDuration` milliseconds, the code applies a constant `rampMotorCurrent` to accelerate the wheel.  
2. **Full-Brake Phase:** Once `rampDuration` elapses, it immediately applies `rampEndBrakeCurrent` to lock the wheel and prepares for slip detection.  
3. **Slip Detection:** While braking, it repeatedly calls `detectSlip()`. When a drop of more than 10 MPH is detected, it sets `slippageDetected` and moves to the ramp-up phase.  
4. **4-Step Ramp:** After slip is detected, brake current is ramped from `rampStartBrakeCurrent` to `rampEndBrakeCurrent` over `rampUpTime` in four equal steps, smoothly restoring braking to regain traction.

*Configure `rampMotorCurrent`, `rampStartBrakeCurrent`, `rampEndBrakeCurrent`, `rampDuration`, and `rampUpTime` to simulate real-world slip events and test your ABS control strategy.*  

---

## 4/21/2025 - Expo Day

### Goal: 
- Print the poster
- Shoot a video with drone 

WE started the day with finishing up the poster and then we shoot a drone video of the skateboard being ridden and on the highest floor of the Gatech hotel parking.

The drone video was edited and displayed at the Expo.

---

## Results

### Slip Benchmarking
We have done initial benchmarking to see how the slip looks like with our sensors. Our MPH data is as shown. There is a very clear drop to below 0 MPH and we found this to be very consistent across tests. This below-0 reading is due to the backlash during wheel lock. However, instead of using this, we decided to detect slip when the wheel speed drops by more than 10 MPH. We have used slow-motion cameras to verify slip, and our detection algorithm is very robust.

![Slip Benchmarking Graph](https://github.gatech.edu/ayongaci3/Senior-Design-ABS-for-Regenerative-Breaks/assets/64290/ce350564-444f-45c7-beff-583e2dc776e7)

*Figure: Wheel speed (MPH) vs. time showing a sudden, sharp drop from cruising speed down to below 0 MPH at the moment of slip. The negative reading reflects sensor backlash during full lock; the consistent >10 MPH drop window is used for reliable slip detection.*

---

### IMU Data Analysis
Our initial plan was to use the accelerometer data to verify slip; however, IMU readings were extremely noisy due to proximity to the motors. After extensive filtering attempts (moving-average, Kalman, low-pass, etc.), no reliable slip signature could be extracted.

---

### Ramp Algorithm Development
Instead of the originally proposed PWM-based approach, we decided that a gradual ramp-up algorithm would serve better as an ABS mechanism.  
1. Our wheel-speed sensors lose track of speed when fully locked, making it impossible to dynamically loosen and reapply brake using PWM alone.  
2. Regenerative braking allows fine tuning of braking current rather than an on/off cutoff.  
3. Observed slip durations are very short (~0.3 s in hallway tests), making a smooth ramp more effective than pulse modulation.

---

### Ramp Algorithm in Action
Whenever a slip is detected, we reduce brake current from the maximum (30 A) down to a fallback level (20 A) and then ramp it back up to 30 A as traction returns. Below is the speed sensor trace with our ABS ramp algorithm engaged.

![ABS Ramp Algorithm Trace](https://github.gatech.edu/ayongaci3/Senior-Design-ABS-for-Regenerative-Breaks/assets/64290/7d3ebc89-7dec-4d10-b5e7-3506804174fd)

*Figure: Wheel speed (MPH) vs. time under ABS: the initial slip drop is arrested by lowering brake current (dip in the trace), then a smooth ramp back to peak braking restores controlled deceleration without full lock.*

---

### Parameter Optimization Results
After initial success, we performed a 2D parameter sweep over ramp-up duration and fallback brake current to minimize stopping distance. The heatmap below shows normalized braking distance for each combination.

![Parameter Sweep Heatmap](https://github.gatech.edu/ayongaci3/Senior-Design-ABS-for-Regenerative-Breaks/assets/64290/2cfecc8f-35a4-4b62-8c8f-6ae0fc2b09f0)

*Figure: Braking distance (color scale) as a function of ramp time (x-axis) and fallback brake current (y-axis). The optimal region (darkest) is at ~0.6 s ramp time and 20 A fallback, reducing distance from 6.35 m (no ABS) to 5.9 m with ABS.*  

---

### Poster and Video
We have put together our findings in our poster.

![image](https://github.gatech.edu/nrajabi3/Senior-Design-ABS-for-Regenerative-Breaks/assets/64290/7aaa57fb-e07f-4673-b9e4-e8b3f2623fa8)

---

# ESP32 Documentation

## Hardware & Resources

### ESP32-C6-DevKitC-1
- The board we received from the **Senior Design Lab**.
-  **Datasheet**: [ESP32-C6-DevKitC-1 User Guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html#header-block)
![image](![Brake System Diagram](https://raw.githubusercontent.com/Nazanin-Rajabi/Senior-Design-ABS-for-Regenerative-Breaks/main/Photos/Figure5.png)
)


### Accelerometer Module
- **Hardware Hookup Guide**: [SparkFun 9DoF IMU ICM-20948](https://learn.sparkfun.com/tutorials/sparkfun-9dof-imu-icm-20948-breakout-hookup-guide#hardware-hookup)

---

## ESP32 BLE Implementation

### Setting Up BLE on ESP32
We initially faced **problems enabling BLE** and establishing a connection. After debugging, we successfully got BLE to work using the following implementation.

### ESP32 BLE Server Code
This code initializes an **ESP32 BLE server**, creates a **custom service and characteristic**, and allows **basic read/write operations** over BLE.

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

// Define service and characteristic UUIDs
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"

BLEServer* pServer = NULL;
BLECharacteristic* pCharacteristic = NULL;

void setup() {
    Serial.begin(115200);
    Serial.println("Starting BLE setup...");

    // Initialize BLE
    BLEDevice::init("ESP32C6-BLE-Example");

    // Create a BLE server
    pServer = BLEDevice::createServer();

    // Create a service
    BLEService *pService = pServer->createService(SERVICE_UUID);

    // Create a characteristic
    pCharacteristic = pService->createCharacteristic(
                        CHARACTERISTIC_UUID,
                        BLECharacteristic::PROPERTY_READ |
                        BLECharacteristic::PROPERTY_WRITE |
                        BLECharacteristic::PROPERTY_NOTIFY
                      );

    // Add a descriptor for notifications
    pCharacteristic->addDescriptor(new BLE2902());

    // Start the service
    pService->start();

    // Start advertising
    BLEAdvertising *pAdvertising = BLEDevice::getAdvertising();
    pAdvertising->addServiceUUID(SERVICE_UUID);
    pAdvertising->setScanResponse(true);
    BLEDevice::startAdvertising();

    Serial.println("BLE is now advertising!");
}

void loop() {
    static unsigned long lastUpdate = 0;

    if (millis() - lastUpdate > 2000) {
        lastUpdate = millis();

        // Write current millis to the characteristic
        String newValue = String(millis());
        pCharacteristic->setValue(newValue.c_str());
        pCharacteristic->notify();

        Serial.println("Notified value: " + newValue);
    }
}
```

---

## Development Environment

### Arduino IDE
- **Official Documentation:** [Arduino IDE v2](https://docs.arduino.cc/software/ide/#ide-v2)
- **Key Notes:**
  - Ensure **USB CDC On Boot** is enabled under **Tools > USB CDC On Boot** to see Serial Monitor output.
- **VESC Library:** SolidGeek (https://github.com/SolidGeek/VescUart.git)

---


