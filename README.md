# Smart-Farming-System-In-Hilly-Regions
Smart Farming System for Hilly Regions uses IoT sensors to collect soil and environmental data in uneven and difficult terrains. It includes NPK-based soil analysis to recommend suitable crops and optimize irrigation. Machine learning models process data to improve productivity and resource efficiency.
# Tech Stack
- IoT Sensors (Soil Moisture, Temperature, Rain Water, vibration, Animal,NPK)
- ESP32, Solar Panel, LCD Display
- Python / Machine Learning
- HTML, CSS, JavaScript, React
  # Features
- Real-time soil monitoring
- NPK-based crop recommendation
- Smart irrigation system
- Works in uneven and hilly terrains
- Improves productivity and resource efficiency
- Provide Electricity using solar panel
- 
  # System Architecture
   # Workflow
    Sensors → ESP32 → WiFi → Backend (Python/Node.js) → Database → Dashboard (React)

# Components Used
- ESP32 Microcontroller  
- Soil Moisture Sensors (S1, S2)  
- NPK Sensor (Soil Nutrients)  
- Rain Sensor  
- LCD Display  
- Battery + Solar Panel (Power Supply)  

# Working Explanation
- Soil moisture sensors (S1, S2) detect whether the soil is wet or dry  
- NPK sensor measures soil nutrients (Nitrogen, Phosphorus, Potassium)  
- Rain sensor detects rainfall conditions  
- ESP32 collects all sensor data and displays real-time values on the LCD screen  
- The system is powered using a battery supported by a solar panel for continuous operation  

- ESP32 sends data to the server using WiFi connection  
- Python/Node.js backend processes the data  
- Data is stored and analyzed for insights  

- The processed data is displayed on a web dashboard built using HTML, CSS, JavaScript, and React  
- Farmers can monitor real-time conditions and make better decisions

  # Future Scope
- Mobile app integration
- Weather prediction system
- Drone-based monitoring
- Fertilizer recommendation system

  # Dashboard
  http://127.0.0.1:5500/index.html

 
