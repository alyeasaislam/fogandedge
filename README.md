# Smart Perimeter Surveillance for Energy Generation Facilities Using Fog Computing

This project simulates a smart perimeter surveillance system for energy generation facilities using Fog Computing, built on top of the iFogSim framework.

## Features

- Models a hierarchical fog computing environment (cloud, fog node, edge device).
- Simulates sensors (PIR, Camera, Fencing) and actuators (Emergency Alert, Health Notification).
- Implements application modules for biometric processing, health analysis, and cloud processing.
- Demonstrates energy-aware module placement and data flow.

## Structure

- `roniEnergySurveillance .java`: Main simulation file. Sets up devices, sensors, actuators, and application logic.

## Requirements

- Java 8+
- iFogSim and its dependencies

## Running the Simulation

1. Ensure all dependencies (iFogSim, CloudSim) are available in your classpath.
2. Compile the Java file:
   ```
   javac -cp ".;path_to_ifogsim_libs/*" roniEnergySurveillance .java
   ```
3. Run the simulation:
   ```
   java -cp ".;path_to_ifogsim_libs/*" org.fog.test.perfeval.roniEnergySurveillance
   ```

## Notes

- The simulation disables logging for performance.
- You can modify device parameters and application logic in the Java file to experiment with different scenarios.

## License

For academic and research purposes only.
