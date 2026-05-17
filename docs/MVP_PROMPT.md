# MVP Implementation Prompt
# GigE Vision Camera Emulator

> **Purpose:** This prompt is designed to guide an AI coding assistant (Claude, GPT-5.5, Kimi K2.6, or similar) through a full MVP implementation of a GigE Vision camera emulator in Python. Feed this prompt at the start of each development session.

---

## Context

You are implementing a **GigE Vision camera emulator** in Python. The goal is to make a virtual camera visible and streamable in **Vimba Viewer** (Allied Vision) — a standard GigE Vision client.

The project repository is at: https://github.com/virgegit/gige-camera-emulator

The implementation must comply with the **GigE Vision 2.0** specification:
- GVCP (GigE Vision Control Protocol) over UDP port 3956
- GVSP (GigE Vision Stream Protocol) over UDP
- GenICam XML device description

All code goes into `src/`. Use Python 3.10+. No external dependencies beyond `numpy` and standard library unless absolutely necessary.

---

## Architecture Overview

```
src/
├── network/
│   ├── gvcp_server.py       # GVCP UDP server (port 3956)
│   ├── gvsp_streamer.py     # GVSP UDP image streamer
│   ├── packet_parser.py     # Parse incoming GVCP packets
│   └── packet_builder.py    # Build GVCP/GVSP response packets
├── camera/
│   ├── virtual_camera.py    # Camera state machine & parameters
│   └── registers.py         # Bootstrap register map
├── image/
│   ├── pattern_generator.py # Test pattern generation (numpy)
│   └── frame_buffer.py      # Frame buffer management
├── genicam/
│   ├── xml_generator.py     # GenICam XML generation
│   └── xml_server.py        # HTTP server to serve XML
├── logging/
│   └── logger.py            # Structured logging
main.py                       # Entry point
```

---

## Stage 1 — Device Discovery

### Goal
The virtual camera must appear in **Vimba Viewer** device list after clicking "Refresh".

### What to implement

#### 1.1 GVCP UDP Server (`src/network/gvcp_server.py`)
- Bind to UDP port **3956** on `0.0.0.0` with `SO_BROADCAST` enabled
- Listen for incoming GVCP packets in a background thread
- Route packets to handlers based on command type

#### 1.2 Packet Parser (`src/network/packet_parser.py`)
Parse the GVCP header structure:
```
Offset  Size  Field
0       1     status (0x00 for commands)
1       1     flags  (0x01 = acknowledge required)
2       2     command (big-endian)
4       2     length  (big-endian)
6       2     req_id  (big-endian)
```
Known command codes:
- `0x0002` — DISCOVERY_CMD
- `0x0004` — FORCEIP_CMD
- `0x0080` — READREG_CMD
- `0x0082` — WRITEREG_CMD
- `0x0084` — READMEM_CMD
- `0x0086` — WRITEMEM_CMD

#### 1.3 DISCOVERY_CMD Handler
When `DISCOVERY_CMD (0x0002)` is received:
- Build and send `DISCOVERY_ACK (0x0003)` packet

`DISCOVERY_ACK` payload (248 bytes total after header):
```
Offset  Size  Field
0       2     status (0x0000 = success)
2       2     command (0x0003)
4       2     length
6       2     req_id
--- payload ---
8       2     spec_version_major (= 2)
10      2     spec_version_minor (= 0)
12      4     device_mode (0x00000001 = transmitter)
16      2     reserved
18      6     mac_address (e.g. 02:00:00:AA:BB:01)
24      4     supported_ip_config (0x00000006 = DHCP+LLA)
28      4     current_ip_config  (0x00000004 = DHCP)
32      4     current_ip         (host IP as 32-bit big-endian)
36      4     subnet_mask
40      4     gateway
44      32    manufacturer_name  ("VirtualCam\0...")
76      32    model_name         ("GigE-Emulator\0...")
108     32    device_version     ("1.0.0\0...")
140     48    manufacturer_info  ("Open Source GigE Emulator\0...")
188     16    serial_number      ("SN00000001\0...")
204     16    user_defined_name  ("VirtualCamera1\0...")
220     512   xml_url            ("Local:camera.xml;..." or HTTP URL)
```

#### 1.4 Bootstrap Register Map (`src/camera/registers.py`)
Implement read access for mandatory Bootstrap registers:
```python
REGISTERS = {
    0x0000: 0x00020000,  # Version (major=2, minor=0)
    0x0004: 0x00000001,  # Device mode (transmitter)
    0x0008: 0x00000000,  # Reserved
    0x000C: 0x00000000,  # Reserved
    0x0010: 0x0200AABB,  # MAC high (02:00:AA:BB)
    0x0014: 0xCC010000,  # MAC low  (:CC:01)
    0x0018: 0x00000006,  # Supported IP config
    0x001C: 0x00000004,  # Current IP config
    0x0024: <host_ip>,   # Current IP (dynamic)
    0x0034: 0xFFFFFF00,  # Subnet mask
    0x0044: <gateway>,   # Default gateway (dynamic)
    0x0048: 0x00000040,  # Manufacturer name (offset)
    # ... see GigE Vision spec Table 2 for full list
    0x0938: 0x00000001,  # Number of stream channels
    0x0940: 0x00000001,  # Number of message channels
    0x0944: 0x00000000,  # Timestamp tick frequency high
    0x0948: 0x00989680,  # Timestamp tick frequency low (10 MHz)
    0x0A00: 0x00000000,  # CCP (Control Channel Privilege) — writable
    0x0D00: 0x00000000,  # SCP (Stream Channel Port) — writable
    0x0D18: 0x00000000,  # SCDA (Stream Channel Destination Address)
}
```

#### 1.5 READREG_CMD Handler
- Parse list of 4-byte register addresses from payload
- Return register values from the register map
- Respond with `READREG_ACK (0x0081)`

#### 1.6 Virtual Camera State (`src/camera/virtual_camera.py`)
```python
class VirtualCamera:
    width: int = 1280
    height: int = 1024
    pixel_format: str = "Mono8"
    fps: float = 10.0
    acquisition_running: bool = False
    control_channel_privilege: int = 0  # CCP register
    stream_channel_port: int = 0
    stream_channel_destination: str = ""
    client_ip: str = ""
    client_port: int = 0
```

### Stage 1 Acceptance Criteria
- [ ] Run `python main.py`
- [ ] Open Vimba Viewer → click Refresh
- [ ] Camera appears as **"VirtualCamera1 (GigE-Emulator)"**
- [ ] No crash; camera shows IP, MAC, model info

---

## Stage 2 — Control Channel + GenICam XML

### Goal
Vimba Viewer can **open** the camera and read its feature tree (Width, Height, PixelFormat, etc.).

### What to implement

#### 2.1 WRITEREG_CMD Handler
- Parse register address + value pairs
- Handle **CCP register (0x0A00)**:
  - `0x00000002` = Exclusive access granted
  - `0x00000000` = Release control
- Handle **SCP register (0x0D00)**: store stream channel port
- Handle **SCDA register (0x0D18)**: store stream destination IP
- Respond with `WRITEREG_ACK (0x0083)`

#### 2.2 READMEM_CMD Handler
- Support reading from memory-mapped string areas (manufacturer name, model name, XML URL)
- Respond with `READMEM_ACK (0x0085)`

#### 2.3 GenICam XML Generator (`src/genicam/xml_generator.py`)
Generate a minimal valid GenICam XML file:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<RegisterDescription
  ModelName="GigE-Emulator"
  VendorName="VirtualCam"
  StandardNameSpace="GEV"
  SchemaMajorVersion="1" SchemaMinorVersion="1" SchemaSubMinorVersion="0"
  MajorVersion="1" MinorVersion="0" SubMinorVersion="0"
  xmlns="http://www.genicam.org/GenApi/Version_1_1"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <Category Name="Root">
    <pFeature>DeviceControl</pFeature>
    <pFeature>ImageFormatControl</pFeature>
    <pFeature>AcquisitionControl</pFeature>
  </Category>

  <Category Name="DeviceControl">
    <pFeature>DeviceVendorName</pFeature>
    <pFeature>DeviceModelName</pFeature>
  </Category>

  <StringReg Name="DeviceVendorName" Address="0x0048" Length="32" AccessMode="RO">
    <ToolTip>Manufacturer name</ToolTip>
  </StringReg>

  <StringReg Name="DeviceModelName" Address="0x0068" Length="32" AccessMode="RO">
    <ToolTip>Model name</ToolTip>
  </StringReg>

  <Category Name="ImageFormatControl">
    <pFeature>Width</pFeature>
    <pFeature>Height</pFeature>
    <pFeature>PixelFormat</pFeature>
  </Category>

  <Integer Name="Width" Address="0x1000" Length="4" AccessMode="RW">
    <Min>1</Min><Max>4096</Max><Inc>1</Inc>
    <Representation>Linear</Representation>
  </Integer>

  <Integer Name="Height" Address="0x1004" Length="4" AccessMode="RW">
    <Min>1</Min><Max>4096</Max><Inc>1</Inc>
    <Representation>Linear</Representation>
  </Integer>

  <Enumeration Name="PixelFormat" Address="0x1008" Length="4" AccessMode="RW">
    <EnumEntry Name="Mono8" Value="0x01080001"/>
    <EnumEntry Name="RGB8" Value="0x02180014"/>
  </Enumeration>

  <Category Name="AcquisitionControl">
    <pFeature>AcquisitionStart</pFeature>
    <pFeature>AcquisitionStop</pFeature>
  </Category>

  <Command Name="AcquisitionStart" Address="0x1100" CommandValue="1" AccessMode="WO">
    <ToolTip>Start image acquisition</ToolTip>
  </Command>

  <Command Name="AcquisitionStop" Address="0x1104" CommandValue="1" AccessMode="WO">
    <ToolTip>Stop image acquisition</ToolTip>
  </Command>

</RegisterDescription>
```

#### 2.4 XML HTTP Server (`src/genicam/xml_server.py`)
- Serve `camera.xml` on `http://<host_ip>:8080/camera.xml`
- Set XML URL in DISCOVERY_ACK to: `http://<host_ip>:8080/camera.xml`
- Start in a background thread

#### 2.5 Heartbeat / Timeout
- Track last READREG or WRITEREG timestamp per client
- If no activity for **3000 ms** → release CCP, log timeout

### Stage 2 Acceptance Criteria
- [ ] Vimba Viewer opens the camera (double-click)
- [ ] Feature tree shows: Width, Height, PixelFormat, AcquisitionStart, AcquisitionStop
- [ ] No "access denied" errors
- [ ] XML loads correctly (check Vimba log)

---

## Stage 3 — GVSP Image Streaming

### Goal
Vimba Viewer shows a **live image stream** (test pattern) when "Start" is pressed.

### What to implement

#### 3.1 AcquisitionStart / AcquisitionStop
- When WriteReg to `0x1100` with value `1` → start acquisition thread
- When WriteReg to `0x1104` with value `1` → stop acquisition thread
- Store client stream destination from SCDA register

#### 3.2 GVSP Packet Builder (`src/network/packet_builder.py`)

For each frame, send three types of GVSP packets over UDP to `(client_ip, stream_port)`:

**LEADER packet** (Data Type = 0x0001):
```
Status:       0x0000
Block ID:     <frame_number, 16-bit>
Packet Format: 0x01 (LEADER)
Packet ID:    0x000000
Timestamp:    8 bytes
Pixel Format: 4 bytes (e.g. 0x01080001 for Mono8)
Size X:       4 bytes (width)
Size Y:       4 bytes (height)
Offset X:     4 bytes (0)
Offset Y:     4 bytes (0)
Padding X:    2 bytes (0)
Padding Y:    2 bytes (0)
```

**PAYLOAD packets** (Data Type = 0x0003):
```
Status:       0x0000
Block ID:     <frame_number>
Packet Format: 0x03 (PAYLOAD)
Packet ID:    <1, 2, 3, ...>
Data:         up to 8192 bytes of raw pixel data
```

**TRAILER packet** (Data Type = 0x0002):
```
Status:       0x0000  
Block ID:     <frame_number>
Packet Format: 0x02 (TRAILER)
Packet ID:    <last_id + 1>
Size Y:       4 bytes (height)
```

#### 3.3 Test Pattern Generator (`src/image/pattern_generator.py`)
```python
import numpy as np

def generate_frame(width: int, height: int, frame_index: int, pattern: str = "checkerboard") -> bytes:
    """Generate test pattern as raw bytes."""
    if pattern == "checkerboard":
        x, y = np.meshgrid(np.arange(width), np.arange(height))
        img = (((x // 64) + (y // 64) + frame_index // 10) % 2 * 255).astype(np.uint8)
    elif pattern == "gradient":
        img = np.tile(np.linspace(0, 255, width, dtype=np.uint8), (height, 1))
    elif pattern == "moving_bar":
        img = np.zeros((height, width), dtype=np.uint8)
        bar_pos = (frame_index * 5) % width
        img[:, bar_pos:bar_pos+40] = 200
    return img.tobytes()
```

#### 3.4 Streaming Loop (`src/network/gvsp_streamer.py`)
```python
class GVSPStreamer:
    def stream_loop(self):
        frame_id = 0
        while self.running:
            frame_data = generate_frame(self.width, self.height, frame_id)
            self.send_frame(frame_data, frame_id)
            frame_id = (frame_id + 1) % 65536
            time.sleep(1.0 / self.fps)

    def send_frame(self, data: bytes, frame_id: int):
        self.send_leader(frame_id)
        packet_size = 8192
        for i, offset in enumerate(range(0, len(data), packet_size), start=1):
            chunk = data[offset:offset + packet_size]
            self.send_payload(frame_id, i, chunk)
        self.send_trailer(frame_id, i + 1)
```

### Stage 3 Acceptance Criteria
- [ ] Click "Start Acquisition" in Vimba Viewer
- [ ] Live image appears (checkerboard or gradient)
- [ ] Frame rate ~10 FPS visible in Vimba
- [ ] No packet errors in Vimba log
- [ ] Click "Stop" — stream stops cleanly

---

## General Implementation Rules

1. **All multi-byte integers in GVCP/GVSP are big-endian** — use `struct.pack(">H", ...)` etc.
2. **GVCP port 3956** is fixed; GVSP destination port comes from SCP register set by client.
3. **Never block** the GVCP thread — use separate threads for streaming.
4. **Log every packet** received and sent with timestamp, direction, command type, req_id.
5. **Validate req_id** — ACK must echo the same req_id as the CMD.
6. **MTU negotiation** — default packet payload size 8192 bytes; honor SCPSPacketSize if written.
7. **CCP register** is the gate — refuse stream commands unless CCP = 0x00000002.

---

## Entry Point (`main.py`)

```python
import threading
import logging
from src.network.gvcp_server import GVCPServer
from src.genicam.xml_server import XMLServer
from src.camera.virtual_camera import VirtualCamera

logging.basicConfig(level=logging.DEBUG, format='%(asctime)s [%(levelname)s] %(message)s')

if __name__ == "__main__":
    camera = VirtualCamera(width=1280, height=1024, fps=10.0)
    
    xml_server = XMLServer(port=8080)
    xml_thread = threading.Thread(target=xml_server.start, daemon=True)
    xml_thread.start()
    
    gvcp = GVCPServer(camera=camera)
    print("[GigE Emulator] Running. Waiting for Vimba Viewer discovery...")
    gvcp.start()  # blocking
```

---

## Testing Checklist

| Step | Tool | Expected Result |
|---|---|---|
| Run `python main.py` | Terminal | No errors, "Waiting for discovery..." |
| Wireshark filter: `udp.port == 3956` | Wireshark | See DISCOVERY_CMD broadcasts from Vimba |
| Refresh in Vimba Viewer | Vimba Viewer | Camera appears in list |
| Double-click camera | Vimba Viewer | Camera opens, feature tree loads |
| Press Start Acquisition | Vimba Viewer | Image stream visible |
| Wireshark filter: `gvsp` | Wireshark | LEADER/PAYLOAD/TRAILER packets visible |

---

## Known Pitfalls

- **Firewall**: Disable Windows Firewall or add rules for UDP 3956 and GVSP port.
- **Network interface**: Bind GVCP to the specific interface connected to the client, not `localhost`.
- **Vimba filter driver**: If Vimba uses a filter driver, it may intercept packets before they reach raw sockets — test without filter driver first.
- **Block ID rollover**: Block ID is 16-bit, must wrap at 65535 → 0.
- **SCDA register**: On some Vimba versions, stream destination is the client's IP; verify by checking SCDA after connection.
- **XML URL format**: Some GigE clients expect `Local:camera.xml;SHA1;size` format instead of HTTP — implement HTTP first as it's simpler.

---

## References

| Resource | Link |
|---|---|
| GigE Vision 2.0 Spec | https://www.visiononline.org/userAssets/aiaUploads/File/GigE_Vision_Specification_2-0-03.pdf |
| GenICam Standard | http://www.genicam.org/ |
| GigE-Cam-Simulator (C# reference) | https://github.com/tomsoftware/GigE-Cam-Simulator |
| Aravis (C reference impl) | https://github.com/AravisProject/aravis |
| GigeVision Python | https://github.com/Touseefelahi/GigeVision |
| Vimba X Developer Guide | https://docs.alliedvision.com/Vimba_X/Vimba_X_DeveloperGuide/ |
