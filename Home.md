# Project Roadmap

## Q1 2025: Core Infrastructure Development

### CI/CD Pipeline Implementation
- Establish CI/CD pipeline using:
  - ESP32 as primary hardware
  - Local Ubuntu laptop as development environment
  - GitHub Actions for automation
  - Integration testing framework

### FOTA (Firmware Over-The-Air) System
- Develop online update mechanism via WiFi
- Implement offline update alternatives:
  1. Access Point (AP) Station mode for direct firmware transfer
  2. Bluetooth-based firmware download using smartphone
  - Create fallback mechanisms for update failures
  - Implement verification system for firmware integrity

## Q2 2025: Sensor Integration and Monitoring Solutions

### Web-Based Monitoring System
- Integration with AWS IoT Core
- Real-time sensor data visualization
- Implementation of various sensor protocols:
  - Temperature and humidity
  - Motion detection
  - Light sensors
  - Custom sensor integration capability
- Historical data tracking
- Alert system for threshold violations

### Mobile Application Development
- Real-time sensor monitoring
- Push notifications for critical events
- Sensor configuration interface
- Offline data caching
- Cross-platform compatibility (iOS/Android)

## Success Metrics
- Successful automated deployments through CI/CD pipeline
- Reliable FOTA updates in both online and offline modes
- Seamless integration with AWS IoT services
- Responsive web and mobile monitoring interfaces
- Comprehensive documentation for each component

## Future Considerations
- Additional sensor type support
- Enhanced security features
- Performance optimization
- Community contribution guidelines
- Extended platform compatibility
