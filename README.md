# GigE Camera Emulator

A software emulator for GigE Vision-compliant cameras on a host computer. Designed for development, testing, and debugging of industrial machine vision systems.

## Features

- **GigE Vision 2.0** compliance (GVCP + GVSP protocols)
- **Device Discovery** with dynamic IP/MAC assignment
- **Image Sources**: static images (BMP, JPEG, TIFF), AVI video sequences, synthesized test patterns
- **GenICam XML** device description generation
- **Multi-camera emulation** on a single host
- **Trigger modes**: software trigger (hardware trigger emulation optional)
- **Network emulation**: packet loss, reordering (optional)
- **GUI / CLI** for configuration and monitoring
- **Logging** for all interactions and errors
- **Cross-platform**: Windows and Linux (x86, ARM)

## Architecture

```
gige-camera-emulator/
├── src/
│   ├── network/        # GVCP, GVSP, discovery
│   ├── image/          # Image sources and pixel format handling
│   ├── genicam/        # GenICam XML generation
│   ├── camera/         # Virtual camera logic and parameters
│   ├── ui/             # GUI / CLI interface
│   └── logging/        # Logging subsystem
├── tests/              # Unit and integration tests
├── docs/               # Documentation
├── examples/           # Usage examples
└── SRS.md              # Software Requirements Specification
```

## Standards

| Standard | Reference |
|---|---|
| GigE Vision 2.0 | [Specification](https://www.visiononline.org/userAssets/aiaUploads/File/GigE_Vision_Specification_2-0-03.pdf) |
| GenICam | [genicam.org](http://www.genicam.org/) |

## Reference Implementation

See also: [GigE-Cam-Simulator](https://github.com/tomsoftware/GigE-Cam-Simulator) — open-source C# reference covering device discovery and software trigger.

## Development Roadmap

1. Network communication module (GVCP, GVSP, discovery)
2. Image generation and processing module
3. GenICam XML integration
4. User interface and logging
5. Compatibility testing with GigE Vision clients

## Performance Targets

- Latency ≤ 75 ms
- Bandwidth up to 125 MB/s
- Multi-core and SSE optimization

## Getting Started

> Documentation coming soon. See `docs/` for installation and configuration guides.

## License

MIT
