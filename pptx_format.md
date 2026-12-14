Boss Mark, I accessed the public repository:

**Repository:** [MarkPagso03/gitGet1](https://github.com/MarkPagso03/gitGet1?utm_source=chatgpt.com)

I found **3 Markdown (**`.md`**) files** in the repository:

1. `accomplishments.md`
2. `sekyu-tech-compa.md`
3. `test_res.md`

I will use these three files as the documentation's source material and exclude the `.docx`, `.gitignore`, and all other non-Markdown files.

# **Technical Documentation – Draft 1**

Based on the three Markdown files in the GitHub repository · Draft for review

**Proposed title:** Technical Documentation of SEKyU System Integration, Hardware Development, and Robot Modeling

**Prepared by:** Mark Angelu E. Pagsolingan

**Organization:** Department of Science and Technology – Advanced Science and Technology Institute (DOST-ASTI)

**Division:** Research and Development Division (RDD)

**Coverage:** August–December 2026

## **Documentation approach**

The documentation will consolidate the recorded activities into technical chapters rather than follow the chronological accomplishment-report format.

The three source files provide different types of information:

| Source file           | Information used                                                                                   |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| `accomplishments.md`  | Project activities, development processes, hardware integration, fabrication, and URDF development |
| `sekyu-tech-compa.md` | Flask-SocketIO versus Flask-Sock comparison and technology selection                               |
| `test_res.md`         | WebSocket testing methodology, performance measurements, and results                               |

The documentation will distinguish between completed implementation, testing, research, and assisted activities. It will not present researched or observed procedures as independently completed implementations.

# **Proposed Table of Contents**

## **1. Introduction**

- 1.1 Project Background
- 1.2 Objectives
- 1.3 Scope and Limitations
- 1.4 Overview of Projects and Technical Activities
- 1.5 Development Methodology

## **2. MQTT Communication and SEKyU Integration**

- 2.1 Overview of MQTT Communication
- 2.2 MQTT Broker and Client Configuration
- 2.3 MQTT Publishing and Subscription
- 2.4 MQTT Server Simulation Development
- 2.5 Device Registration and Device-Initiated Communication
- 2.6 ESP32 Development and Wireless Connectivity
- 2.7 SEKyU Server-to-Device Integration
- 2.8 Communication Testing and Troubleshooting
- 2.9 Final MQTT Integration and Observations

## **3. SEKyU Device Installation and Hardware Integration**

- 3.1 Overview of the SEKyU Device
- 3.2 Hardware Components and Configuration
- 3.3 SEKyU Hardware Measurements and Positioning
- 3.4 Device Installation and Attachment
- 3.5 Mounting Evaluation and Redesign Techniques
- 3.6 Hardware Accessibility and Structural Improvements
- 3.7 Final Hardware Integration and Installation Evaluation

## **4. SEKyU Dashboard Module – WebSocket Implementation**

- 4.1 Overview of the SEKyU Dashboard Module
- 4.2 Existing Device Status Communication and Data Flow
- 4.3 Introduction to WebSocket Communication
- 4.4 Evaluation of WebSocket Libraries
- 4.5 Flask-SocketIO versus Flask-Sock
- 4.6 Flask-SocketIO Integration
- 4.7 Redis Message Queue Configuration
- 4.8 MQTT and WebSocket Integration
- 4.9 Real-Time Device Status Updates
- 4.10 WebSocket Implementation and Testing
- 4.11 Performance and Latency Testing
- 4.12 Comparative Performance Analysis
- 4.13 Final WebSocket Implementation

## **5. 3D Design, Sensor Mounting, and Printing**

- 5.1 Overview of 3D Design and Fabrication
- 5.2 CAD Modeling Environment and Design Process
- 5.3 RPLIDAR A2 Damping Bracket Design
- 5.4 RPLIDAR Mounting Redesign
- 5.5 Structural Sensor Mounting and Casing
- 5.6 Depth Camera Casing and Mounting
- 5.7 V-Slot Mounting Design
- 5.8 SEKyU RFID Reader Enclosure Design
- 5.9 Design Modifications and Improvements
- 5.10 3D Printing Preparation and Configuration
- 5.11 Printing, Test Fitting, and Troubleshooting
- 5.12 Final Fabricated Components

## **6. Project AUS – Hardware and Electronics Integration**

- 6.1 Overview of Project AUS
- 6.2 Hardware Components and System Architecture
- 6.3 Bidirectional Logic Level Shifter
- 6.4 Circuit Schematic Design Using EasyEDA
- 6.5 Electronics and Wiring Configuration
- 6.6 Arduino IDE and OpenCR Configuration
- 6.7 Logic-Side Hardware Integration
- 6.8 Prototype Disassembly and Reassembly
- 6.9 Wiring and Electrical Troubleshooting
- 6.10 AUS Body Enclosure Fabrication
- 6.11 Final Hardware Configuration

## **7. ROS and URDF Robot Model Development**

- 7.1 Introduction to ROS and URDF
- 7.2 Development Environment Setup
- 7.3 Required Packages and Dependencies
- 7.4 Robot Model Structure
- 7.5 Links and Joints Configuration
- 7.6 Component Positioning and Dimensions
- 7.7 Visual and Collision Properties
- 7.8 Coordinate Frames and Transformations
- 7.9 Model Visualization and Testing
- 7.10 Model Verification and Refinement
- 7.11 Final URDF Robot Model

## **8. Conclusion and Recommendations**

- 8.1 Summary of Technical Accomplishments
- 8.2 Software Development and Integration
- 8.3 Hardware Development and Fabrication
- 8.4 Testing and Validation Results
- 8.5 Recommendations for Future Development

## **9. References**

## **10. Appendices**

- Appendix A – Source Files and Repository References
- Appendix B – Technical Drawings and CAD Models
- Appendix C – Circuit Schematic Diagrams
- Appendix D – Configuration Files
- Appendix E – WebSocket Performance Test Results
- Appendix F – URDF Model Files
- Appendix G – Hardware Integration Photographs
- Appendix H – Additional Technical Documentation

# **Initial Technical Content Draft**

The following sections establish the intended content of each chapter. These are technical-documentation drafts, not merely headings. Details that are not available in the Markdown sources are identified rather than assumed.

## **1. Introduction**

### **1.1 Project Background**

The internship activities under the Research and Development Division of DOST-ASTI involved software development, hardware integration, electronics prototyping, computer-aided design, and robotic modeling.

The primary technical activities documented in this report involved the SEKyU project and Project AUS. These activities covered MQTT-based device communication, real-time dashboard updates using WebSocket, hardware installation, 3D component design and fabrication, and the development of a robot model using ROS and URDF.

The work also involved evaluating software libraries, preparing development environments, testing communication systems, troubleshooting hardware, and documenting the corresponding implementation processes.

### **1.2 Objectives**

The general objective was to contribute to the development, integration, testing, and documentation of software and hardware components used in the assigned projects.

The specific objectives were:

1. Study and implement MQTT-based communication between the SEKyU server and devices.
2. Develop and integrate WebSocket communication into the SEKyU Dashboard Module.
3. Evaluate and compare available real-time communication libraries.
4. Design, fabricate, and improve hardware enclosures and sensor mounting components.
5. Assist in Project AUS electronics integration and prototype assembly.
6. Develop and visualize a robot model using ROS and URDF.
7. Conduct testing, troubleshooting, and technical documentation of the completed activities.

### **1.3 Scope and Limitations**

This documentation covers the technical activities recorded from August to December 2026.

The scope includes:

- MQTT server simulation and device communication.
- SEKyU Dashboard WebSocket implementation.
- Flask-SocketIO and Flask-Sock technical evaluation.
- Redis message queue integration.
- SEKyU hardware installation and mounting evaluation.
- CAD modeling and 3D printing.
- Project AUS electronics integration.
- ROS and URDF robot modeling.

The documentation is limited to the implementation details, measurements, configurations, and test results available in the supplied Markdown files. Hardware specifications, exact electrical pin assignments, complete MQTT topic definitions, and some software configuration details are not yet documented in those sources.

## **2. MQTT Communication and SEKyU Integration**

### **2.1 Overview of MQTT Communication**

MQTT was studied and utilized as a communication mechanism for exchanging messages between the SEKyU server and its connected devices.

The work involved understanding the MQTT communication model, monitoring published messages, and troubleshooting communication between the server and the device.

### **2.2 MQTT Broker and Client Configuration**

Eclipse Mosquitto was installed locally to provide an environment for studying and testing MQTT communication.

The following commands were used to explore the broker and client functionality:

| Command         | Purpose                            |
| --------------- | ---------------------------------- |
| `mosquitto`     | Start the MQTT broker              |
| `mosquitto_sub` | Subscribe to an MQTT topic         |
| `mosquitto_pub` | Publish a message to an MQTT topic |

These commands were used to understand message publishing, subscription handling, and broker communication.

### **2.3 MQTT Server Simulation Development**

A simple MQTT server simulation was developed to demonstrate device communication and message handling.

The initial implementation was developed using standalone code and was subsequently refactored into reusable, class-based programming.

The simulation was extended to support:

- Device registration.
- Device access.
- Device-initiated communication.
- Message handling and server responses.

The refactoring also involved troubleshooting incorrect data passing, response-method errors, and class-usage issues.

### **2.4 Device Registration and Device-Initiated Communication**

The MQTT server simulation was extended to handle device registration and access-related communication.

This provided an opportunity to examine how devices initiate communication with the server and how the server processes their requests.

The specific registration payload, authentication mechanism, and message schema should be included once the corresponding implementation details are available.

### **2.5 ESP32 Development and Wireless Connectivity**

ESP32 development tools were prepared using:

- Visual Studio Code
- ESP-IDF
- PlatformIO
- Thonny

The ESP32 network module was studied, including its Access Point (AP) and Station (STA) operating modes.

Initial connectivity tests were conducted to understand wireless network configuration and device connectivity.

### **2.6 SEKyU Server-to-Device Integration**

Integration testing was conducted between the SEKyU server and the device.

The activities included monitoring published MQTT messages, testing the server-to-device connection, and checking MQTT server monitoring through the SEKyU administrator site.

The administrator site was also used to add Guest and Employee user credentials during initial integration activities.

### **2.7 Communication Testing and Troubleshooting**

The MQTT communication activities involved identifying and resolving issues related to message transmission and data handling.

One documented issue involved the device receiving an unexpected data type from the server. The device was reprogrammed to accept the required data type.

Other activities included checking MQTT connections, restarting an unavailable local MQTT server, and verifying message communication between the server and connected applications.

### **2.8 Final MQTT Integration and Observations**

The documented activities established practical experience in MQTT broker configuration, message publishing and subscription, server simulation, and device communication.

The MQTT server simulation also demonstrated the importance of reusable programming structures and systematic debugging when developing communication services.

*Technical information requiring further documentation:* Exact broker configuration, topic names, payload structures, connection credentials, and final device communication architecture.

## **3. SEKyU Device Installation and Hardware Integration**

### **3.1 Overview of the SEKyU Device**

The SEKyU project involved integrating hardware components with the existing device and software infrastructure.

The hardware activities covered component measurement, physical mounting, installation, and evaluation of the device's positioning and structural arrangement.

### **3.2 Hardware Components and Configuration**

The hardware integration activities involved inspecting and measuring the available SEKyU components to determine their proper positioning and installation requirements.

The work also included reviewing the physical arrangement of the hardware and identifying possible modifications to improve mounting and accessibility.

### **3.3 SEKyU Hardware Measurements and Positioning**

Measurements were conducted during the hardware mounting and installation activities.

The purpose was to ensure that the components could be properly positioned and attached to their designated installation locations.

### **3.4 Device Installation and Attachment**

The installation activities involved accompanying Sir Lyndon during the attachment and integration of the SEKyU device into its designated location.

The process included:

- Checking the device's physical placement.
- Assisting in hardware mounting.
- Evaluating component positioning.
- Observing adjustments during installation.
- Checking the overall physical arrangement.

### **3.5 Mounting Evaluation and Redesign Techniques**

During installation, certain mounting limitations required evaluation and possible redesign solutions.

The work involved observing different approaches to improve the mounting arrangement and address physical design limitations.

One documented improvement involved redesigning a component to provide better access to bolts and nuts.

The use of flanged features was also identified as a structural design approach for improving strength.

### **3.6 Hardware Accessibility and Structural Improvements**

The mounting evaluation emphasized the importance of considering accessibility when designing hardware components.

A component may have appropriate dimensions and structural properties but still present installation difficulties when its fasteners are difficult to reach.

The redesign process therefore considered both structural strength and ease of assembly.

### **3.7 Final Hardware Integration and Installation Evaluation**

The SEKyU hardware integration activities involved installation assistance, mounting evaluation, and assessment of the implemented redesign solutions.

The final checking process focused on the device attachment, physical arrangement, positioning, and accessibility of the installed components.

## **4. SEKyU Dashboard Module – WebSocket Implementation**

### **4.1 Overview of the SEKyU Dashboard Module**

The SEKyU Dashboard Module provides a software interface for monitoring device information and status.

One of the development activities involved improving the communication mechanism responsible for updating the device's active and inactive status indicators.

The existing implementation used Pusher. The development work evaluated and integrated Flask-SocketIO as an alternative real-time communication solution.

### **4.2 Existing Device Status Communication and Data Flow**

The initial development activity involved examining how the device heartbeat information was transmitted and displayed in the dashboard.

A data flow diagram was created to identify the different files, code paths, and components responsible for device blinking.

The process involved examining the existing JavaScript implementation and tracing the flow of heartbeat information through the system.

Because some JavaScript files were already compiled, `js-beautify` was used to make portions of the code more readable during the investigation.

The resulting data flow analysis served as the foundation for implementing the new communication mechanism.

### **4.3 Introduction to WebSocket Communication**

WebSocket was evaluated as a real-time communication technology for exchanging data between the server and connected web clients.

Unlike traditional request-based communication, WebSocket maintains a persistent connection that allows messages to be transmitted without repeatedly establishing individual HTTP requests.

The technology was considered suitable for the SEKyU Dashboard because of its need for responsive device status updates.

### **4.4 Evaluation of WebSocket Libraries**

Two Flask-compatible libraries were evaluated:

- Flask-SocketIO
- Flask-Sock

The evaluation considered communication protocols, event handling, broadcasting, reconnection mechanisms, Redis integration, Celery compatibility, and implementation complexity.

### **4.5 Flask-SocketIO versus Flask-Sock**

The comparison produced the following results:

| Evaluation criteria       | Flask-SocketIO                               | Flask-Sock                              |
| ------------------------- | -------------------------------------------- | --------------------------------------- |
| Communication protocol    | Socket.IO                                    | Standard WebSocket                      |
| Event-based communication | Built-in                                     | Manual implementation                   |
| Broadcasting              | Built-in                                     | Manual implementation                   |
| Rooms and namespaces      | Supported                                    | Not natively supported                  |
| Automatic reconnection    | Supported                                    | Manual implementation                   |
| Acknowledgements          | Built-in                                     | Manual implementation                   |
| Redis integration         | Built-in message queue support               | Custom implementation                   |
| Celery integration        | Supports external event emission             | Additional implementation               |
| Scalability               | Supports multiple workers with configuration | Depends on custom connection management |

Flask-SocketIO was selected because its built-in event handling, broadcasting, Redis message queue integration, and support for external processes aligned better with the SEKyU Dashboard requirements.

### **4.6 Flask-SocketIO Integration**

The implementation was divided into three development phases.

**Phase 1 – Existing Data Flow Analysis**

- Examined the device blinking implementation.
- Identified relevant files and code paths.
- Created a data flow diagram.
- Reviewed the existing heartbeat communication process.

**Phase 2 – Simulated Dashboard Implementation**

- Researched and evaluated WebSocket libraries.
- Tested the selected library in a simulated dashboard.
- Established the initial WebSocket connection.
- Tested real-time data communication.
- Configured communication between the application and supporting services.

**Phase 3 – Actual SEKyU Dashboard Integration**

- Integrated Flask-SocketIO into the actual dashboard.
- Implemented the communication mechanism.
- Addressed namespace and connection-handling issues.
- Optimized data transmission.
- Submitted the initial pull request.
- Incorporated review suggestions and removed unused code.

### **4.7 Redis Message Queue Configuration**

Redis was used as a message queue to support communication between different application processes.

The implementation required configuring the services so that the MQTT-related processes and the dashboard application could communicate through the appropriate message queue.

During development, several issues were encountered involving Redis connectivity, virtual environments, and communication between Windows and the Linux environment.

These issues were addressed through environment reconfiguration and the use of a Linux-based development environment through Windows Subsystem for Linux.

The development also highlighted the importance of configuring dedicated communication channels to avoid connection and channel-mapping problems.

### **4.8 MQTT and WebSocket Integration**

The integration involved connecting the existing MQTT communication infrastructure with the WebSocket-based dashboard implementation.

The development activities focused on ensuring that messages originating from the MQTT-related processes could be forwarded through the Redis message queue and delivered to connected dashboard clients.

The implementation required resolving connection and namespace-related issues.

### **4.9 Real-Time Device Status Updates**

The primary application of the WebSocket implementation was to support the real-time visualization of SEKyU device status.

Heartbeat information was used to determine whether a device was active or inactive.

The dashboard's frontend received status updates through the real-time communication mechanism instead of relying solely on continuous polling.

### **4.10 WebSocket Implementation and Testing**

Testing was initially performed using a simulated SEKyU Dashboard before integrating the implementation into the actual dashboard.

The implementation was evaluated through connection establishment, event transmission, and client-side message reception.

The completed development was submitted through a pull request, followed by revisions based on review suggestions.

### **4.11 Performance and Latency Testing**

A performance test was conducted on November 29, 2026, to compare the existing Pusher implementation with Flask-SocketIO.

Both implementations used the following testing configuration:

| Parameter          | Configuration                    |
| ------------------ | -------------------------------- |
| Total messages     | 100                              |
| Message interval   | 100 milliseconds                 |
| Transmission rate  | Approximately 10 messages/second |
| Receiving endpoint | Connected web client             |
| Measurement method | Client-side timestamp comparison |
| Measurement unit   | Milliseconds                     |

Each message contained a unique test identifier, sequence number, and transmission timestamp.

The receiving JavaScript client calculated delivery latency using `Date.now()`.

### **4.12 Comparative Performance Analysis**

The following table presents the actual recorded results.

| Performance metric   | Pusher   | Flask-SocketIO |
| -------------------- | -------- | -------------- |
| Messages transmitted | 100      | 100            |
| Messages received    | 100      | 100            |
| Reception rate       | 100%     | 100%           |
| Average latency      | 48.23 ms | 2.87 ms        |
| Minimum latency      | 39.00 ms | 1.97 ms        |
| Maximum latency      | 71.00 ms | 15.31 ms       |
| Median latency       | 48.00 ms | 2.67 ms        |
| 95th percentile      | 51.05 ms | 3.43 ms        |

Average Message Delivery Latency

Comparison of recorded average latency during the 100-message test.

0 ms15 ms30 ms45 ms60 msPusherFlask-SocketIO

The Flask-SocketIO implementation achieved an average latency of 2.87 milliseconds, compared with 48.23 milliseconds for Pusher.

This represents an approximately 94.06% reduction in average message delivery latency. Based on the measured average latency, Flask-SocketIO delivered messages approximately 16.82 times faster than Pusher.

Both implementations successfully received all 100 transmitted messages, resulting in an observed reception rate of 100%.

Although Flask-SocketIO recorded an initial latency spike of 15.31 milliseconds, its subsequent measurements were generally within the 2–3 millisecond range.

### **4.13 Final WebSocket Implementation**

Based on the technical comparison and performance testing, Flask-SocketIO was selected as the real-time communication solution for the SEKyU Dashboard Module.

The implementation provided a more suitable architecture for event-based communication, Redis integration, and external process communication.

The results supported the selection of Flask-SocketIO for the dashboard's real-time device status requirements.

## **5. 3D Design, Sensor Mounting, and Printing**

### **5.1 Overview of 3D Design and Fabrication**

The 3D design and fabrication activities involved creating and improving mechanical components for the assigned projects.

The designs included sensor mounts, protective enclosures, mounting brackets, and hardware components.

Fusion 360 was used for CAD modeling, while 3D printing was used to fabricate and evaluate the designs.

### **5.2 CAD Modeling Environment and Design Process**

The design process involved:

1. Reviewing available hardware specifications and measurements.
2. Creating initial CAD models.
3. Modifying component dimensions and geometry.
4. Evaluating mounting orientation and accessibility.
5. Preparing models for slicing and printing.
6. Conducting physical fitting and inspection.
7. Refining designs based on observed limitations.

The design process also involved using Fusion 360 features such as loft operations, design history modification, and parametric modeling.

### **5.3 RPLIDAR A2 Damping Bracket Design**

An initial damping bracket was designed for the RPLIDAR A2.

The purpose of the design was to provide a mounting structure incorporating a damper to address mechanical vibration.

An initial 3D printing test was conducted to evaluate the design.

### **5.4 RPLIDAR Mounting Redesign**

The initial mounting design was subsequently redesigned to achieve better stability and rigidity.

The modifications considered the mounting structure, materials, and attachment method.

A revised design was printed and tested to evaluate its physical suitability.

### **5.5 Structural Sensor Mounting and Casing**

A structural sensor mounting and casing were designed and fabricated.

The initial design underwent several improvements to provide greater axis flexibility and structural rigidity.

A C-shaped arm was introduced to improve the flexibility of the mounting arrangement.

Additional snap-fit features were incorporated into the design.

The final design was fabricated through 3D printing and evaluated through physical fitting.

### **5.6 Depth Camera Casing and Mounting**

A casing and mounting structure for the depth camera were designed and 3D-printed.

The mounting design was intended to provide a suitable physical arrangement for the camera while allowing adjustments to its orientation.

The design was presented together with its fabricated components and intended functions.

### **5.7 V-Slot Mounting Design**

A V-slot mounting design was developed to support different installation orientations.

The design allowed the mounting component to be used vertically or horizontally, with an adjustable tilt.

The development process involved multiple design modifications to achieve the desired configuration.

### **5.8 SEKyU RFID Reader Enclosure Design**

The SEKyU RFID reader enclosure was designed using Fusion 360.

The design process involved reviewing available component documentation and measurements.

The enclosure included design features such as:

- Labels and identification text.
- Screw inserts.
- Port openings.
- Internal component placement.
- Structural enclosure features.

The intended enclosure was designed around the Arduino Uno and Adafruit PN532 RFID reader.

Because the actual hardware components were unavailable during the initial design process, online documentation, component specifications, and reference images were used.

The initial design was subsequently refined through 3D testing and physical fitting.

### **5.9 Design Modifications and Improvements**

Several design limitations were identified during the modeling and fabrication process.

These included incorrect measurements, insufficient axis flexibility, mounting accessibility, and physical fitting issues.

The designs were modified through repeated adjustments and test fitting.

The RFID reader enclosure also underwent a second design iteration, referred to as Version 2.

### **5.10 3D Printing Preparation and Configuration**

The 3D printing process required configuring the slicing parameters and checking the model before fabrication.

The documented adjustments included:

- Modifying wall thickness.
- Adding brims to improve print adhesion.
- Adjusting density settings.
- Reconfiguring model slicing.
- Setting printing pauses for embedded components.
- Checking the positioning of individual STL models.

### **5.11 Printing, Test Fitting, and Troubleshooting**

Several printing issues were encountered, including filament clogging, print deformation, detachment, and dimensional inaccuracies.

The troubleshooting procedures included:

- Reinstalling the filament.
- Adjusting printing configurations.
- Increasing wall thickness.
- Adding brims.
- Cold pulling.
- Forced extrusion.
- Redesigning and reprinting components.

Physical inspection and test fitting were used to identify discrepancies between the CAD model and the fabricated components.

### **5.12 Final Fabricated Components**

The documented fabricated components included:

1. RPLIDAR A2 damping bracket.
2. Redesigned RPLIDAR mounting.
3. Structural sensor mounting and casing.
4. Depth camera casing and mounting.
5. V-slot mounting component.
6. SEKyU RFID reader enclosure, including Version 2.

## **6. Project AUS – Hardware and Electronics Integration**

### **6.1 Overview of Project AUS**

Project AUS involved hardware prototyping and electronics integration activities.

The documented work focused on the bidirectional logic level shifter, OpenCR connections, wiring, prototype assembly, and enclosure fabrication.

### **6.2 Hardware Components and System Architecture**

The available documentation identifies the following hardware components:

- OpenCR board.
- Motor driver.
- Bidirectional logic level shifter.
- Project AUS prototype components.
- Wiring and electrical connectors.
- AUS body enclosure.

The complete system architecture and detailed component specifications are not included in the Markdown sources.

### **6.3 Bidirectional Logic Level Shifter**

A bidirectional logic level shifter was used to establish the required connections between the OpenCR board and the motor driver.

Both 4-channel and 8-channel bidirectional level shifters were included in the hardware assembly activities.

### **6.4 Circuit Schematic Design Using EasyEDA**

A schematic diagram was created using EasyEDA to represent the connection of the bidirectional logic level shifter between the OpenCR and motor driver.

The schematic underwent modifications during the design process to improve the intended connection arrangement.

### **6.5 Electronics and Wiring Configuration**

The electronics integration activities included soldering and wiring the level shifter modules.

The work involved preparing the required electrical connections and checking the logic-side wiring.

The 4-channel and 8-channel level shifters were soldered and wired during the prototyping activities.

### **6.6 Arduino IDE and OpenCR Configuration**

Arduino IDE was installed, together with the required OpenCR board support.

This prepared the development environment for working with the OpenCR board.

An installation issue involving network timeout and caching was encountered. The problem was addressed by removing the cache files and retrying the installation.

### **6.7 Logic-Side Hardware Integration**

The logic-side connections of Project AUS were tested to verify the electrical connections between the relevant components.

Continuity and voltage testing were used to investigate the absence of power output during troubleshooting.

### **6.8 Prototype Disassembly and Reassembly**

The existing Project AUS prototype was disassembled and partially reassembled to achieve a lower and more compact arrangement.

An additional prototype was also assembled using available hardware components.

Due to limited bolts and nuts, some components were recovered from the previous prototype.

### **6.9 Wiring and Electrical Troubleshooting**

The wiring configuration was reviewed and rearranged to improve visibility and simplify troubleshooting.

Excess wire was addressed through wire crimping and adjustments.

The process also involved identifying the purpose of individual wires and hardware modules.

### **6.10 AUS Body Enclosure Fabrication**

The AUS body enclosure underwent 3D printing and fabrication.

The printing process was monitored to ensure the quality of the fabricated components.

Minor printing errors were addressed through surface refinement and inspection.

### **6.11 Final Hardware Configuration**

The final hardware activities involved wiring, soldering, prototype assembly, and enclosure fabrication.

The documentation should include the final circuit schematic, actual wiring photographs, component layout, and verified electrical connections to provide a complete hardware reference.

## **7. ROS and URDF Robot Model Development**

### **7.1 Introduction to ROS and URDF**

The Robot Operating System (ROS) and Unified Robot Description Format (URDF) were studied as part of the robot modeling activities.

URDF provides a structured way to describe robot components and their physical relationships through links and joints.

The development activities involved studying the required tools, configuring the environment, creating the initial robot model structure, and testing its visualization.

### **7.2 Development Environment Setup**

The development environment was prepared to support ROS and URDF model development.

The setup activities included researching the required software tools, installation procedures, and dependencies.

### **7.3 Required Packages and Dependencies**

The required ROS packages and visualization tools were researched during the environment preparation.

The specific package names and installed versions are not included in the available Markdown files and must be documented from the actual development environment.

### **7.4 Robot Model Structure**

The robot model was developed based on available hardware references and measurements.

The initial structure was created by defining individual links and joints.

Each component was positioned and oriented to represent the physical robot assembly.

### **7.5 Links and Joints Configuration**

The URDF model incorporated links and joints to represent the robot's physical structure.

The development process involved arranging the links and defining their relationships.

The model was refined by adjusting the component positioning, dimensions, and joint relationships.

### **7.6 Component Positioning and Dimensions**

Available hardware references and measurements were used to determine the positioning and dimensions of the individual robot components.

The model underwent refinement to improve the alignment and representation of the robot assembly.

### **7.7 Visual and Collision Properties**

The URDF structure and syntax were studied, including visual and collision properties.

These properties are important in representing the robot's physical appearance and collision geometry.

The actual geometry definitions and collision configurations should be included from the final URDF source files.

### **7.8 Coordinate Frames and Transformations**

Coordinate frames and transformations are relevant to defining the relative positioning and orientation of robot components.

However, the available Markdown sources do not specify the actual frame names, origins, or transformation values used in the final model.

These should be obtained from the URDF files.

### **7.9 Model Visualization and Testing**

The URDF model was tested and visualized to inspect the structure and alignment of its components.

The process involved checking the arrangement of links and joints and refining their positioning based on the available references.

### **7.10 Model Verification and Refinement**

The model underwent further refinement to improve the representation and connection of its components.

The final checking process focused on ensuring that the robot's links and joints were properly represented.

### **7.11 Final URDF Robot Model**

The final URDF model represented the robot assembly using the defined links, joints, component dimensions, and positioning information.

The final model files should be included in the appendices together with their corresponding visualization and configuration references.

## **8. Conclusion and Recommendations**

### **8.1 Summary of Technical Accomplishments**

The documented activities covered software development, hardware integration, electronics prototyping, CAD modeling, 3D fabrication, and robotic modeling.

The major technical outputs included:

- Development and integration of Flask-SocketIO into the SEKyU Dashboard Module.
- Evaluation and selection of Flask-SocketIO over Flask-Sock.
- Performance comparison between Pusher and Flask-SocketIO.
- MQTT server simulation and device communication activities.
- SEKyU device installation and mounting evaluation.
- Development and fabrication of sensor mounts and RFID reader enclosures.
- Project AUS electronics integration and prototype assembly.
- ROS and URDF robot model development.

### **8.2 Software Development and Integration**

The software development activities demonstrated the application of Python-based frameworks, MQTT communication, Redis message queues, and real-time WebSocket communication.

The Flask-SocketIO implementation provided a measurable improvement in average message delivery latency compared with the existing Pusher implementation under the documented testing conditions.

### **8.3 Hardware Development and Fabrication**

The hardware activities demonstrated the importance of iterative design, accurate measurements, proper mounting, and physical testing.

The fabrication process also highlighted the need to consider accessibility, structural rigidity, and component compatibility when developing mechanical enclosures and mounting structures.

### **8.4 Testing and Validation Results**

The WebSocket performance test demonstrated that both implementations successfully received all 100 test messages.

Flask-SocketIO achieved a 94.06% reduction in average message delivery latency compared with Pusher.

The hardware activities also involved physical inspection, test fitting, continuity testing, voltage testing, and troubleshooting.

### **8.5 Recommendations for Future Development**

The following recommendations are proposed based on the documented activities:

1. Maintain complete technical documentation of MQTT topics, message structures, and communication configurations.
2. Conduct additional WebSocket performance tests under different message volumes and operating conditions.
3. Maintain consistent Redis channel configuration across communicating services.
4. Validate mechanical designs using actual hardware dimensions before final fabrication.
5. Include electrical diagrams and wiring references for future hardware maintenance.
6. Maintain versioned CAD and URDF files to support future modifications.
7. Conduct additional hardware and system integration tests after installation.

## **9. References**

The following references are identified in the Markdown source files.

1\. Flask-SocketIO Documentation – Introduction.\


[Flask-SocketIO Introduction](https://flask-socketio.readthedocs.io/en/stable/intro.html?utm_source=chatgpt.com)

2\. Flask-SocketIO Documentation – Getting Started.\


[Flask-SocketIO Getting Started](https://flask-socketio.readthedocs.io/en/latest/getting_started.html?utm_source=chatgpt.com)

3\. Flask-Sock Documentation.\


[Flask-Sock Documentation](https://flask-sock.readthedocs.io/en/latest/?utm_source=chatgpt.com)

4\. Flask-Sock Documentation – Supported Web Servers.\


[Flask-Sock Supported Web Servers](https://flask-sock.readthedocs.io/en/latest/web_servers.html?utm_source=chatgpt.com)

5\. Eclipse Mosquitto Documentation.\


[Mosquitto Documentation](https://mosquitto.org/documentation/?utm_source=chatgpt.com)

6\. ROS Documentation.\


[ROS Documentation](https://docs.ros.org/?utm_source=chatgpt.com)

7\. URDF Documentation.\


[URDF Documentation](https://wiki.ros.org/urdf?utm_source=chatgpt.com)

*Note: References 5–7 are suggested additions for the technologies documented in the accomplishments. They were not listed in the supplied Markdown files.*

## **10. Appendices**

The appendices should contain supporting technical materials that are too detailed to include in the main chapters.

| Appendix | Required materials                                |
| -------- | ------------------------------------------------- |
| A        | Source code and repository references             |
| B        | Fusion 360 designs and STL files                  |
| C        | EasyEDA circuit schematics                        |
| D        | MQTT and Redis configuration files                |
| E        | WebSocket test data and performance results       |
| F        | URDF and ROS configuration files                  |
| G        | Hardware installation and integration photographs |
| H        | 3D printing photographs and fabricated components |

# **Important findings before finalizing the documentation**

There are some gaps in the three Markdown files that should be addressed before converting this draft into a complete technical document.

| Chapter            | Available information                                              | Additional information needed                                       |
| ------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------- |
| MQTT               | Mosquitto installation, commands, simulation, device communication | Actual topics, payloads, broker settings, architecture              |
| SEKyU installation | Mounting, measurements, installation assistance, redesign          | Actual dimensions, mounting drawings, final photographs             |
| WebSocket          | Library comparison, implementation phases, performance results     | Final source code, configuration, event definitions, Redis settings |
| 3D design          | Design activities, modifications, printing problems                | CAD files, dimensions, STL files, slicer settings                   |
| Project AUS        | Schematic development, level shifters, wiring, assembly            | Pin assignments, circuit diagram, voltage specifications            |
| ROS/URDF           | Links, joints, model refinement and visualization                  | Actual URDF files, frame names, dimensions, package versions        |

**Two important documentation considerations:**

1\. The accomplishment file contains entries dated December 16–23, 2026. Since the current date is December 15, these entries must not be presented as completed activities yet. They should be verified and updated when the activities are actually completed.

2\. The MQTT, hardware, AUS, and URDF chapters currently have less implementation detail than the WebSocket chapter. The WebSocket chapter can be developed into a more complete technical reference because its comparison report and performance test report contain measurable results and implementation decisions.

## **Recommended next step**

I recommend reviewing and approving this table of contents and initial draft before expanding individual chapters. The most important chapter to develop in greater technical depth is **Chapter 4 – SEKyU Dashboard Module: WebSocket Implementation**, since it has the strongest supporting technical evidence, including the library comparison and actual performance measurements.

**Source files reviewed:** [accomplishments.md](https://github.com/MarkPagso03/gitGet1/blob/master/accomplishments.md?utm_source=chatgpt.com), [sekyu-tech-compa.md](https://github.com/MarkPagso03/gitGet1/blob/master/sekyu-tech-compa.md?utm_source=chatgpt.com), and [test_res.md](https://github.com/MarkPagso03/gitGet1/blob/master/test_res.md?utm_source=chatgpt.com).
