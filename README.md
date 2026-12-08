# Blind Bend Vehicle Collision Warning System

## Project Overview

The Blind Bend Vehicle Collision Warning System is an IoT-based safety concept designed to reduce the risk of vehicle collisions on narrow roads, especially at sharp turns, hairpin bends, hilly roads and areas with limited visibility.

At blind curves, drivers may not be able to see vehicles approaching from the opposite direction. This project proposes a system that detects vehicles approaching from either side using ultrasonic sensors and provides advance warnings through electronic display boards, LEDs and buzzers.

The project consists of two parts:

1. **HTML Road Simulation:** A browser-based visual demonstration of the proposed system.
2. **Hardware Prototype:** An ESP32-based implementation using ultrasonic sensors and warning components.

---

## 1. HTML Road Simulation

The HTML simulation provides a visual representation of how the proposed collision warning system would operate on a blind bend.

It is designed to demonstrate the road layout, sensor placement, vehicle detection and warning mechanism without requiring physical hardware.

### Features

- **Site Plan View:** Displays a top-down representation of a narrow mountain road, blind bend, vehicle positions, ultrasonic sensor locations and warning boards.
- **Driver View:** Provides a driver's-eye perspective of an Indian-style hill road, including a blind curve, roadside barriers, road markings, warning signage and an approaching vehicle animation.
- **Four Ultrasonic Sensor Controls:** Allows users to manually adjust the distance readings of sensors S1, S2, S3 and S4.
- **Vehicle Detection:** Detects simulated vehicles based on the configured distance threshold.
- **Warning Display:** Changes the warning-board messages according to the detected vehicle direction.
- **LED and Buzzer Indication:** Simulates the activation of warning indicators.
- **Scenario Testing:** Includes predefined scenarios for a vehicle approaching from Side A, Side B, both directions, and a clear road.

### How to Run

1. Download the `blind_turn_road_simulation_standalone.html` file.
2. Open the file using a modern web browser such as Google Chrome.
3. Select either **Site Plan** or **Driver View**.
4. Use the sensor sliders or scenario buttons to simulate approaching vehicles.
5. Observe how the warning boards, vehicle indicators and system status change.

The simulation runs independently in the browser and does not require an ESP32 connection or an MQTT broker.

### Detection Logic

The simulation uses a configurable detection threshold of 150 cm.

- If S1 or S3 detects an object within 150 cm, a vehicle is considered present on Side A.
- If S2 or S4 detects an object within 150 cm, a vehicle is considered present on Side B.
- If vehicles are detected on both sides, both warning boards display STOP.
- If a vehicle is detected on only one side, the opposite side receives a warning.
- If neither side detects a vehicle, the system displays ROAD CLEAR.

---

## 2. Hardware Implementation

The proposed physical prototype uses an ESP32 microcontroller to detect approaching vehicles and activate warning indicators.

### Components Required

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 development board | 1 | Main controller |
| HC-SR04 ultrasonic sensors | 4 | Vehicle/object detection |
| OLED displays (SSD1306) | 2 | Display warning messages |
| LEDs | 2 | Visual warning indicators |
| Buzzers | 2 | Audible alerts |
| Resistors | As required | LED current limiting and voltage-divider circuits |
| Breadboard / PCB | 1 | Circuit connections |
| Jumper wires | As required | Electrical connections |
| 5V regulated power supply | 1 | Power for sensors and other components |

### Working Principle

1. Four ultrasonic sensors are installed around the blind bend, with two sensors assigned to each approach.
2. Each sensor continuously measures the distance of an approaching object.
3. The ESP32 reads the sensor values and compares them with the configured detection threshold.
4. When a vehicle is detected on one side, the ESP32 activates the warning system on the opposite side.
5. The OLED display shows an appropriate warning message.
6. The LED and buzzer provide additional visual and audible alerts.
7. When vehicles are detected on both sides, both approaches receive a STOP warning.

### Hardware Detection Logic

| Detection condition | Warning action |
|---|---|
| No vehicle detected | Both sides display ROAD CLEAR |
| Vehicle detected on Side A | Side B receives a warning |
| Vehicle detected on Side B | Side A receives a warning |
| Vehicles detected on both sides | Both sides display STOP |

---

## 3. Converting the Simulation into a Hardware Prototype

The HTML simulation demonstrates the expected behaviour of the system. To implement the same concept physically, the simulated sensor readings must be replaced with readings from actual ultrasonic sensors connected to an ESP32.

### Step-by-Step Implementation

**Step 1: Assemble the circuit**

Connect the four HC-SR04 sensors, two OLED displays, LEDs and buzzers to the ESP32 according to the circuit diagram.

**Step 2: Upload the ESP32 program**

Program the ESP32 using the Arduino IDE or Wokwi. The program should continuously read the four ultrasonic sensors and apply the same detection logic used in the HTML simulation.

**Step 3: Install the sensors**

For a demonstration prototype, place the sensors at suitable positions along the two approaches to the blind bend. Their orientation should allow them to detect approaching vehicles.

**Step 4: Install warning indicators**

Place an OLED or suitable electronic warning board on each approach so that drivers can see the warning before entering the blind bend. LEDs and buzzers can provide additional alerts.

**Step 5: Test the system**

Test the prototype by moving objects or model vehicles in front of the sensors. Verify that the correct warning is displayed on the opposite approach.

**Step 6: Test both approaches simultaneously**

Simulate vehicles approaching from both directions and check whether both warning boards display STOP.

---

## 4. Proposed System Architecture

The physical system can be divided into three main stages:

1. **Input Stage:** Ultrasonic sensors detect approaching vehicles and measure their distances.
2. **Processing Stage:** The ESP32 processes the sensor readings and determines the road condition.
3. **Output Stage:** OLED displays, LEDs and buzzers provide warnings to approaching drivers.

---

## 5. Future Enhancements

- Replace the prototype warning displays with larger outdoor LED signboards.
- Use weather-resistant sensor enclosures.
- Add solar-powered operation for remote road locations.
- Introduce wireless communication between the two road approaches.
- Use radar or other suitable vehicle-detection sensors for greater detection reliability.
- Add vehicle speed estimation and approach-direction detection.
- Implement fail-safe alerts and system health monitoring.

---

## 6. Limitations

- The HTML simulation is a visual demonstration and does not represent actual road physics.
- Ultrasonic sensors have limited detection range and can be affected by rain, road conditions, sensor positioning and vehicle surfaces.
- A prototype using four sensors may not reliably detect every type of vehicle or traffic situation.
- The system requires extensive field testing and validation before it can be considered for real-world road deployment.

**Note:** This project is an academic prototype intended to demonstrate a possible blind-bend collision warning mechanism. It should not be used as a substitute for certified road-safety equipment.
