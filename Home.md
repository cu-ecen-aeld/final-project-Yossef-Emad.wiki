Welcome to the final-project-Yossef-Emad wiki!
Objectives: -

Real-time Monitoring: -

To design and implement an embedded product capable of monitoring important readings of the battery power of Electric Vehicles (EV) in real-time.

Critical Information Display: -

To display critical battery information such as Remaining Capacity, Remaining Range in kilometers, Current, Voltage, and Power.

User Interaction: -

To enable users to interact with the system by adjusting the kilometer range and setting battery threshold levels for low battery capacity warnings.

Graphical Visualization: -

To provide users with a graphical visualization of battery information through a TFT touch screen display.

Buzzer Alert: -

To activate a buzzer alert when the battery capacity falls below a user-defined threshold.

Hardware: -

The hardware components used in this project include:

Embedded microcontroller or microprocessor (STM8S00F)
LCD (16X2) and TFT touch screen display
Zener diode, power resistor, pull up resistor
Buck module
External buttons for user input
JK-BMS (Battery Management System) with UART communication
Power source (e.g., battery, power adapter)
Methodologies: -

The project was approached through the following methodologies:

Hardware Integration: -

Hardware components including the microcontroller, TFT touch screen display, external buttons, and JK-BMS were integrated to form a cohesive system.

UART Communication: -

UART (Universal Asynchronous Receiver-Transmitter) communication protocol was utilized to establish communication between the microcontroller and the JK-BMS for receiving battery data.

User Interface Design: -

A user-friendly interface was designed for the TFT touch screen display to allow users to view battery information and interact with the system.

Data Processing: -

Received battery data was processed and analyzed to extract relevant information such as remaining capacity, remaining range, current, voltage, and power.

Graphical Visualization: - Graphical visualization techniques were employed to present battery information in an intuitive and easily understandable manner on the TFT touch screen display. User Input Handling: -

External buttons were programmed to handle user input for adjusting kilometer range and setting battery threshold levels.

Implementation: -

The implementation of the project involved the following steps:

Hardware Setup: -

Assemble and connect the hardware components including the microcontroller, TFT touch screen display, external buttons, and JK-BMS.

Microcontroller Programming: -

Write firmware code for the microcontroller to handle UART communication with the JK-BMS, process received data, and control the TFT touch screen display.

User Interface Development: -

Develop the user interface for the TFT touch screen display to display battery information and allow user interaction.

Data Processing and Visualization: -

Implement algorithms to process battery data received via UART and generate graphical visualizations for display on the TFT touch screen.

User Input Handling: -

Program the microcontroller to respond to user input from external buttons for adjusting kilometer range and setting battery threshold levels.