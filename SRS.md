# Software Requirements Specification
# GigE Camera Emulator

## Overview

This software emulates a GigE camera on a host computer in compliance with the GigE Vision standard. It is intended for the development, testing, and debugging of industrial machine vision systems. The software emulates the behavior of a real GigE camera over the network, supporting device discovery, control command processing, and image data transmission.

---

## Functional Requirements

### 1. Network Communication

#### 1.1 Device Discovery
- Implement GigE Vision device discovery (broadcast-based) allowing clients to find the emulated camera on the network.
- Support dynamic IP address assignment and camera identification.

#### 1.2 GigE Vision Control Protocol (GVCP)
- Process control and configuration commands: set resolution, frame rate, trigger mode, etc.
- Support stream channels for transmitting image and configuration data.

#### 1.3 GigE Vision Streaming Protocol (GVSP)
- Fragment image data into packets and transmit via UDP/IP.
- Implement packet loss detection and retransmission (RESEND mechanism).

#### 1.4 Network Support
- Compatible with 1 GbE and 10 GbE Ethernet.
- Wi-Fi transmission support *(optional)*.

---

### 2. Image Generation

#### 2.1 Image Sources
- Static images: BMP, JPEG, TIFF.
- Video sequences: AVI files.
- Synthesized test patterns.
- Custom image/data loading by user.

#### 2.2 Pixel Formats
- Support GenICam PFNC pixel formats (monochrome and color).
- 3D point cloud formats *(optional)*.

#### 2.3 Image Compression
- JPEG and H.264 encoders *(optional)*.
- Automatic per-frame compression for bandwidth optimization.

---

### 3. Configuration and Control

#### 3.1 Camera Parameters
- Configurable: resolution (W×H), frame rate, pixel format, exposure time, gain *(optional)*.
- Parameters controllable via GVCP commands.

#### 3.2 Trigger Modes
- Software trigger: send image on trigger command.
- Hardware trigger emulation *(optional)*.

#### 3.3 GenICam Compliance
- Generate XML device description file per GenICam standard.
- Support GenICam feature control interface.

---

### 4. Synchronization and Multi-Camera Support

#### 4.1 PTP (IEEE-1588)
- Support Precision Time Protocol for multi-camera synchronization *(optional)*.

#### 4.2 Multiple Virtual Cameras
- Emulate several virtual cameras on one host, each with unique IP/MAC.

---

### 5. Error Handling and Network Emulation

#### 5.1 Error Handling
- GigE Vision packet retransmission (RESEND).
- Handle network disconnections and timeouts.

#### 5.2 Network Condition Emulation *(optional)*
- Emulate packet reordering and loss for robustness testing.

---

### 6. User Interface

#### 6.1 GUI / CLI
- Start/stop emulation.
- Configure camera parameters and network settings.
- Real-time monitoring of network traffic and camera status.

#### 6.2 Logging
- Record all interactions, commands, and errors for debugging.

---

### 7. Performance and Optimization

- Multi-core processor support and SSE instruction optimization.
- Firewall traversal and packet size (MTU) negotiation.
- Exclusive access mode and switching control.

---

### 8. Additional Features *(Optional)*

- RGB to Bayer raw format conversion.
- 16-bit to 10/12-bit compressed format conversion.
- Linescan camera mode emulation.
- Interface conversion: analog, USB, CameraLink → virtual GigE.
- Video splitting into multiple stream channels.

---

## Non-Functional Requirements

### 1. Standards and Compatibility
- GigE Vision 2.0+ specification compliance.
- GenICam for device feature description.
- Compatible with major GigE Vision client software and hardware receivers.

### 2. Platform Support
- Windows and Linux (x86, ARM).
- Recommended languages: C++, C#, or Python.

### 3. Performance
- Latency target: ≤ 75 ms.
- Bandwidth: up to 125 MB/s.

---

## Reference Resources

| Resource | Description | Link |
|---|---|---|
| GigE Vision Specification | GigE Vision 2.0 standard | [Link](https://www.visiononline.org/userAssets/aiaUploads/File/GigE_Vision_Specification_2-0-03.pdf) |
| GenICam Standard | Official GenICam website | [Link](http://www.genicam.org/) |
| GigE-Cam-Simulator | Open source C# reference | [Link](https://github.com/tomsoftware/GigE-Cam-Simulator) |
