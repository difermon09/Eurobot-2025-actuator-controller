# Eurobot-2025-actuator-controller 

This document explains the actuator software I developed for the main competition robot used by my university team in Eurobot 2025. It describes the architecture, responsibilities of each module, and highlights a few representative code fragments that show design and implementation approach.

## Overview

- Purpose: control the robot's actuator subsystem (elevator, rail, magnets). The actuator runs on a microcontroller that exposes a compact serial protocol, and a ROS2/Python hardware interface validates and forwards planner commands to the controller.
- Stack: Arduino C++ for embedded control, and Python (ROS2) for the hardware interface node and integration.

## Main components

- `Elevator` (embedded C++): controls dual stepper motors that raise/lower the elevator to discrete floors and supports step-based movements, acceleration profiles and RPM configuration.
- `Rail` (embedded C++): controls an extend/retract rail mechanism with acceleration, constant-run and deceleration phases.
- `Magnets` (embedded C++): manages side and central electromagnets used by the actuator to attach/release game pieces.
- `hardware_interface.py` (Python ROS2): validates incoming actuator orders, formats the serial payload and writes to the microcontroller port.

## Representative code fragments

The following snippets are intentionally compact and non-sensitive: they illustrate class design, method responsibilities and coding style.

1) Elevator header:

```cpp

class Elevator {
  public:
    Elevator(int sPinR, int dPinR, int sPinL, int dPinL);
    void setRPMFloor(float minRPM, float maxRPM);
    void moveByFloors(int floor);
    void moveBySteps(int steps, int dir, float rpm);

  private:
    int stepPinR, dirPinR, stepPinL, dirPinL;
    int currentSteps;
    int floorSteps[4];
    int rpmToDelay(float rpm);
    void up(); void down();
    void stepMotor(int delayTime);
    void accelerate(int steps);
    void runConstant(int steps, int delayTime);
    void decelerate(int steps);
};
```

2) Precise timing conversion — converting RPM to microsecond delay between steps:

```cpp
int Elevator::rpmToDelay(float rpm) {
  // 200 steps per revolution (example); compute microseconds between steps
  return (60L * 1000000L) / (rpm * 200);
}
```

3) Magnets header:

```cpp
// Magnets.h (excerpt)
class Magnets {
  public:
    Magnets(int sideways_pin, int central_pin);
    // action: 'a' (activate) or 'd' (deactivate)
    // cans: 'l' (sideways) or 'c' (central)
    void activate_desactivate(char action, char cans);
};
```

4) Hardware interface — validates orders before sending to serial:

```python
def actuator_orders_callback(self, request, response):
    order = request.order.strip()
    parts = order.split()
    # Basic validation example: 'm d s' or 'e f 1' or 'r s 120 80'
    if parts[0] == 'm' and len(parts) >= 3:
        # check direction and magnet type
        response.confirmation = (parts[1] in ('d','a') and parts[2] in ('s','c'))
    # ... other validation branches ...
    if response.confirmation:
        payload = f"X{order}Y"
        self.ser.write(payload.encode('utf-8'))
    return response
```

## Contact / hiring note

If you want to review more of my work or discuss this project, check the public repos on my GitHub profile or contact me directly. I developed this actuator software as part of the university robotics team for competition use, additional robot-specific integrations were kept in the team's private repositories.

