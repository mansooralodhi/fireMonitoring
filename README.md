# Fire Monitoring System

A Raspberry Pi-based fire and smoke monitoring prototype that reads PM2.5 measurements from an Arduino-connected dust sensor, captures images with a Raspberry Pi camera, sends email notifications, and presents live readings through a Flask web page.

## Features

- Reads PM2.5 smoke measurements from an SDS dust sensor over serial
- Runs sensor and camera operations on background threads
- Begins capturing timestamped images when PM2.5 smoke readings reach above a configured threshold
- Keeps capturing until the monitoring process is stopped
- Serves smoke readings and the latest captured image as JSON
- Refreshes the browser dashboard automatically
- Sends a Gmail notification containing the smoke reading and a captured image
- Includes example Arduino sketches for smoke-sensor and potentiometer input

## Software Features and Learning Outcomes

- **Multithreading:** Uses separate threads for continuous smoke-sensor readings and camera image capture
- **Hardware communication:** Communicates with an Arduino and PM2.5 sensor over a serial USB connection
- **Camera integration:** Controls a Raspberry Pi Camera Module and maintains timestamped image capture
- **Email notifications:** Builds an HTML email and attaches monitoring evidence
- **Web development:** Uses Flask, JSON routes, HTML, JavaScript, and jQuery for live monitoring
- **Real-time monitoring:** Updates smoke quantity and captured images without manually refreshing the page
- **Data processing:** Converts and presents sensor readings and timestamped monitoring data

## How It Works

1. `McuThread` opens `/dev/ttyUSB0` or `/dev/ttyUSB1` and reads a numeric PM2.5 value from the Arduino.
2. Once the PM2.5 reading reaches above the configured smoke threshold, `CameraThread` initializes the Raspberry Pi camera and begins adding timestamped images to the server image buffer.
3. `Server` starts Flask on port `5000`, exposing a dashboard at `/` and live JSON data at `/data`.
4. `EmailNotifier` prompts for the configured Gmail account password, builds an HTML email, and attaches the captured image.

The web dashboard updates the smoke quantity every second and refreshes the image every five seconds.

## Hardware Requirements

- Raspberry Pi
- Raspberry Pi Camera Module
- Arduino-compatible board
- PM2.5/SDS dust sensor
- Serial connection between the Raspberry Pi and Arduino
- Optional buzzer
- Network access for the Flask server and email delivery

The Arduino smoke sketch uses the `SdsDustSensor` library and serial output at `9600` baud.

## Software Requirements

- Raspberry Pi OS or another compatible Linux environment
- Python 3
- Flask
- `pyserial`
- `picamera`
- Arduino IDE for uploading the sketches

Install the Python project and required packages:

```bash
python3 -m pip install flask pyserial picamera
python3 -m pip install -e .
```

## Configuration

Before running the project:

1. Upload `src/mcu_module/read_smoke_sensor/read_smoke_sensor.ino` to the Arduino board. Install the required `SdsDustSensor` library in the Arduino IDE first.
2. Connect the Arduino to `/dev/ttyUSB0` or `/dev/ttyUSB1`.
3. Create `src/server/static/images/` if it does not exist and ensure it is writable.
4. Add one recipient email per line to `src/email_module/recipient_emails.txt`.
5. Set `sender_address` in `src/email_module/email_notifier.py` to a Gmail account.
6. Update `host_ip` and `host_port` in `EmailNotifier` if the server address differs from `192.168.146.38:5000`.
7. Set the smoke threshold for the monitoring logic and the Arduino separately, and align both values to the sensitivity expected for the environment.

Run the application from `src/server` so relative paths resolve to the server resources:

```bash
cd src/server
PYTHONPATH=../.. python3 server.py
```

Open `http://<raspberry-pi-ip>:5000/` in a browser. The server binds to all network interfaces.

## API

### `GET /`

Returns the live monitoring dashboard.

### `GET /data`

Returns JSON containing:

```json
{
  "img_url": "static/images/image_timestamp.png",
  "smoke_quantity": 12.5,
  "timestamp": "14:25:10 / 08-12-2026"
}
```

## Security and Prototype Notes

- The email password is entered at runtime and should not be stored in the source file.
- Gmail may require an app password or an appropriately configured SMTP alternative.
- The current implementation is a prototype and does not use authentication or TLS for the Flask dashboard.
- Hardware paths, GPIO configuration, threshold values, and network addresses may need adjustment for your setup.
- Camera image buffer handling and the smoke threshold currently need careful validation before field deployment.
