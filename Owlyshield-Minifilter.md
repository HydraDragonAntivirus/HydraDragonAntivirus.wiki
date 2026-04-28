# Owlyshield Minifilter: File Activity Tracking

Owlyshield uses a standard Windows File System Minifilter to monitor all I/O activity.

## Purpose
- **Telemetry Generation**: Every file open, read, write, and delete is recorded and sent to the user-mode engine.
- **Behavioral Context**: Provides the raw data needed for the novelty detection engine to understand "normal" app behavior.

## Real-Time Response
- **Ransomware Blocking**: If the XGBoost model identifies a process as a "wiper" or "ransomware" based on I/O patterns, the driver can block further write requests.
- **Process Context**: Associates every I/O operation with the originating process PID and image path.
