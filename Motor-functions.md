# UART Motor Functions Documentation

This document provides detailed explanations of all UART communication functions used to control the CubeMars AK60-6 motor in this thesis project.

---

## Table of Contents
- [Connection & Communication](#connection--communication)
- [Control Functions](#control-functions)
- [Status & Position Query Functions](#status--position-query-functions)
- [Internal Protocol Functions](#internal-protocol-functions)
- [Utility Functions](#utility-functions)

---

## Connection & Communication

### `__init__(port, baudrate)`
**Description:** Initializes the motor controller and establishes a UART serial connection.

**Parameters:**
- `port`: Serial port path (e.g., `/dev/ttyTHS1` on Linux, `COM3` on Windows)
- `baudrate`: Communication speed in bits per second (default: 921600 baud)

**Purpose:** Sets up the serial connection parameters and automatically calls the internal `_connect()` method to establish communication with the motor controller.

---

### `_connect()`
**Description:** Establishes the physical UART serial connection to the motor.

**Parameters:** None

**Purpose:** Opens the serial port with the specified baudrate and connection settings (no hardware flow control). Includes a 0.1-second stabilization delay to ensure the connection is ready before sending commands.

---

### `check_communication()`
**Description:** Verifies that the motor is responding to UART commands.

**Parameters:** None

**Returns:** `True` if motor responds successfully, `False` otherwise

**Purpose:** Attempts to get motor status multiple times to confirm bidirectional UART communication is working. This is useful for detecting if the motor is powered on and properly connected.

---

### `close()`
**Description:** Safely closes the UART serial connection.

**Parameters:** None

**Purpose:** Stops the motor (sets all control values to zero) and closes the serial port to free system resources. Should be called when finished using the motor.

---

## Control Functions

### `set_position(position_degrees)`
**Description:** Commands the motor to move to a specific absolute position in degrees.

**Command Code:** `0x4A` (CMD_SET_POSITION)

**Parameters:**
- `position_degrees`: Target position in degrees (range: -360° to +360°)

**Purpose:** Sets the motor's target position using the motor's position control mode. The motor will attempt to reach and hold this position. Position is limited to ±360° for safety in the exosuit application. The position value is scaled by 100 and sent as a 32-bit integer via UART.

---

### `set_velocity(velocity_erpm)`
**Description:** Sets the motor velocity in electrical revolutions per minute (ERPM).

**Command Code:** `0x49` (CMD_SET_SPEED)

**Parameters:**
- `velocity_erpm`: Target velocity in ERPM (electrical RPM)

**Purpose:** Commands the motor to rotate at a specific speed. Positive values rotate in one direction, negative values in the opposite direction. The velocity is sent as a 32-bit signed integer over UART. Useful for controlled motion at constant speed.

---

### `move_to_position_with_speed(target_degrees, motor_speed_erpm, step_delay)`
**Description:** Moves to a target position using velocity control, then holds position.

**Parameters:**
- `target_degrees`: Target position in degrees
- `motor_speed_erpm`: Speed to move at in ERPM
- `step_delay`: Delay between control steps (default: 0.05 seconds)

**Purpose:** Combines velocity and position control for smooth, speed-controlled movement. First uses velocity mode to move toward the target at a specified speed, then switches to position mode to hold the final position. Includes automatic movement time estimation.

---

### `set_duty_cycle(duty_cycle_percent)`
**Description:** Sets the motor's PWM duty cycle as a percentage.

**Command Code:** `0x46` (CMD_SET_DUTY)

**Parameters:**
- `duty_cycle_percent`: Duty cycle value from -1.0 to +1.0 (where 1.0 = 100%)

**Purpose:** Directly controls the motor's power output via pulse-width modulation. Positive values drive the motor forward, negative values in reverse. The value is scaled by 100,000 and sent as a 32-bit integer. Limited to ±0.95 (95%) to prevent saturation.

---

### `set_current(current_amps)`
**Description:** Sets the motor current in amperes.

**Command Code:** `0x47` (CMD_SET_CURRENT)

**Parameters:**
- `current_amps`: Target current in Amps

**Purpose:** Commands a specific current to the motor windings. Current control is useful for torque control since torque is proportional to current. The current value is scaled by 1000 (converting to milliamps) and sent as a 32-bit integer over UART.

---

### `stop()`
**Description:** Immediately stops the motor.

**Parameters:** None

**Purpose:** Emergency stop function that sets duty cycle, current, and velocity all to zero via UART commands. Brings the motor to a safe stopped state.

---

## Status & Position Query Functions

### `get_status()`
**Description:** Requests comprehensive motor status information via UART.

**Command Code:** `0x45` (CMD_GET_STATUS)

**Parameters:** None

**Returns:** Raw status bytes received from motor

**Purpose:** Sends a status query command that requests all motor parameters including temperature, current, voltage, position, velocity, duty cycle, and error flags. The motor responds with a complete status packet that is automatically parsed and logged.

---

### `get_position()`
**Description:** Requests current motor position via UART.

**Command Code:** `0x4C` (CMD_GET_POSITION)

**Parameters:** None

**Returns:** Raw response bytes containing position data

**Purpose:** Lightweight query that only requests the current position from the motor. Updates every 10ms internally. More efficient than `get_status()` when only position feedback is needed. The position is returned as a 32-bit floating-point value in degrees.

---

## Internal Protocol Functions

### `_build_frame(cmd, payload)`
**Description:** Constructs a complete CubeMars UART protocol frame.

**Parameters:**
- `cmd`: Command byte (e.g., 0x46, 0x47, 0x49, 0x4A)
- `payload`: Command-specific data bytes

**Returns:** Complete frame ready to transmit

**Frame Structure:**
```
| AA | DataLength | CMD | Payload | CRC_H | CRC_L | BB |
```

**Purpose:** Builds UART frames according to the CubeMars protocol specification. Automatically calculates frame length and CRC16 checksum. The frame starts with `0xAA`, ends with `0xBB`, and includes a 16-bit CRC for error detection.

---

### `_crc16(data)`
**Description:** Calculates CRC16-CCITT checksum for error detection.

**Parameters:**
- `data`: Bytes to calculate checksum over

**Returns:** 16-bit CRC checksum value

**Purpose:** Implements the CRC16-CCITT algorithm using a lookup table for efficient checksum calculation. Ensures data integrity over the UART connection by detecting transmission errors. Both the host and motor verify this checksum.

---

### `_send_frame(frame)`
**Description:** Transmits a frame over UART and receives the motor's response.

**Parameters:**
- `frame`: Complete protocol frame to send

**Returns:** Response bytes from motor

**Purpose:** Handles the low-level UART transmission and reception. Writes the frame to the serial port, waits for response (with 0.1s delay), reads any available response bytes, and automatically parses the response. Tracks communication failures to detect disconnected or powered-off motors.

---

### `_parse_motor_response(response)`
**Description:** Parses and interprets motor response frames received via UART.

**Parameters:**
- `response`: Raw response bytes from motor

**Purpose:** Decodes the motor's response according to the protocol specification. Validates frame structure (checks for `0xAA` start and `0xBB` end bytes), extracts the command type and payload, and routes to appropriate parsing functions. Logs detailed response information for debugging.

---

### `_parse_full_status(payload)`
**Description:** Parses the complete status response payload.

**Parameters:**
- `payload`: Status data bytes from a 0x45 command response

**Purpose:** Extracts and interprets all motor status values including temperature, current, voltage, position, velocity, duty cycle, and error codes from the full status response. Uses the MotorStatusParser to decode scaled integer values back to engineering units.

---

### `_get_command_from_frame(frame)`
**Description:** Extracts the command byte from a protocol frame.

**Parameters:**
- `frame`: Frame bytes

**Returns:** Command byte (at index 2 of frame)

**Purpose:** Helper function to identify which command a frame represents. Used for tracking communication failures and response parsing.

---

## Utility Functions

### `_estimate_movement_time(target_degrees, motor_speed_erpm)`
**Description:** Estimates time required to reach a position at given speed.

**Parameters:**
- `target_degrees`: Target position in degrees
- `motor_speed_erpm`: Motor speed in ERPM

**Returns:** Estimated time in seconds

**Purpose:** Converts ERPM to degrees per second and calculates travel time. Used by `move_to_position_with_speed()` to determine how long to apply velocity before switching to position hold. The conversion formula is: `degrees/sec = (ERPM / 60) × 360`.

---

### `__enter__()` and `__exit__()`
**Description:** Context manager methods for safe resource handling.

**Purpose:** Enables using the motor controller with Python's `with` statement:
```python
with CubeMarsAK606v3(port='/dev/ttyTHS1') as motor:
    motor.set_position(90)
```
Automatically closes the UART connection when exiting the context, ensuring proper cleanup even if errors occur.

---

## UART Protocol Summary

**Communication Settings:**
- **Baudrate:** 921600 bps
- **Data bits:** 8
- **Stop bits:** 1
- **Parity:** None
- **Flow control:** None (no RTS/CTS or DSR/DTR)

**Frame Format:**
```
Start | Length | Command | Payload | CRC_High | CRC_Low | End
 0xAA |  1-255 |  0x4X   | 0-252B  |   1 B    |   1 B   | 0xBB
```

**Command Codes:**
- `0x13`: Get specific parameters (bit field based)
- `0x45`: Get all motor status
- `0x46`: Set duty cycle
- `0x47`: Set current
- `0x49`: Set velocity
- `0x4A`: Set position
- `0x4C`: Get position

All commands use big-endian byte order for multi-byte values.

---

## Safety Features

All control functions include safety limits:
- **Position:** Limited to ±360° (±1 full rotation)
- **Velocity:** Clamped to safe ERPM range
- **Duty Cycle:** Limited to ±95% to prevent saturation
- **Current:** Clamped to safe amperage range

The motor controller automatically logs warnings when attempting to exceed limits and clamps values to safe ranges before transmission over UART.

---

*This documentation is part of a thesis project on motor control for exosuit applications using the CubeMars AK60-6 motor with UART communication protocol.*
