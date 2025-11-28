Overview

        This project implements a bidirectional communication bridge between a CH9121 UART–Ethernet module and an MQTT broker. It allows UART data to be transmitted over Ethernet, forwarded to MQTT topics, and vice‑versa.


System Architecture


1. CH9121 Ethernet → Python TCP Socket → MQTT (Publish)

         • Python connects to CH9121 over TCP.

         • Data received from Ethernet is printed in raw and text formats.

         • It is then published to a designated MQTT topic.

2. MQTT (Subscribe) → Python → CH9121 Ethernet

         • Python subscribes to an MQTT topic.

         • Incoming MQTT messages are sent to the CH9121 TCP socket.


Features

   • Full duplex UART ↔ Ethernet ↔ MQTT communication
   • Live logs for:
   • UART RX/TX
   • Ethernet RX/TX
   • MQTT RX/TX
   • Supports payloads

   •Independent background threads:

      • MQTT loop
      • CH9121 RX loop
      • Simple and configurable

Configuration

 •  CH9121 TCP Server

 •  IP: 192.168.150.101

 •  Port: 5000

 •  Must be set in CH9121 using its configuration tool.


MQTT TOPICS

     Purpose                 |   Topic
                             | 
     UART → MQTT (Publish)   | device/ch1
     MQTT → UART (Subscribe) | device/ch1/recv



Data Flow

   UART <-> CH9121 <-> TCP <-> Python Script <-> MQTT Broker <-> Subscribers



Code Structure


• Main Components

   • start_mqtt() – Handles MQTT connection and receive loop.

   • on_message() – Handles incoming MQTT messages and forwards them to UART.

   • rx_loop() – Handles incoming UART data and publishes it to MQTT.

   • Main loop – Reads terminal input (optional) and sends it to UART and MQTT.




SOURCE CODE

import socket
import threading
import paho.mqtt.client as mqtt

# === CH9121 TCP server info (UART1) ===
CH_IP = "192.168.150.101"   # CH9121 IP
CH_PORT = 5000            # UART1 TCP server port

# === MQTT broker info ===
MQTT_HOST = "iot.reyax.com"
MQTT_PORT = 1883
MQTT_CLIENT_ID = "110"
MQTT_USER = "q3uVGN8dva"
MQTT_PASS = "TVVAhEhKmy"

TOPIC_UART_TX = "device/ch1"        # UART -> MQTT
TOPIC_UART_RX = "device/ch1/recv"   # MQTT -> UART

sock = None  # global TCP socket


# ========== MQTT CALLBACKS ==========

def on_connect(client, userdata, flags, rc, props=None):
    print("\n[MQTT] Connected, rc =", rc)
    client.subscribe(TOPIC_UART_RX)
    print(f"[MQTT] Subscribed to {TOPIC_UART_RX}")


def on_message(client, userdata, msg):
    global sock
    data = msg.payload

    # Print raw MQTT message received
    print(f"\n[MQTT RX] Topic={msg.topic}  Data={data}")

    # Send to CH9121 Ethernet
    if sock:
        try:
            print(f"[ETH TX] {data}")  # LOG ETHERNET TRANSMIT
            sock.sendall(data + b"\r\n")
        except Exception as e:
            print("[ETH TX ERROR]:", e)


# ========== MQTT SETUP ==========

mqtt_client = mqtt.Client(
    client_id=MQTT_CLIENT_ID,
    callback_api_version=mqtt.CallbackAPIVersion.VERSION2
)
mqtt_client.username_pw_set(MQTT_USER, MQTT_PASS)
mqtt_client.on_connect = on_connect
mqtt_client.on_message = on_message


def start_mqtt():
    mqtt_client.connect(MQTT_HOST, MQTT_PORT, keepalive=60)
    mqtt_client.loop_forever()


# ========== CH9121 TCP CONNECT ==========

print(f"Connecting to CH9121 at {CH_IP}:{CH_PORT} ...")
sock = socket.socket()
sock.connect((CH_IP, CH_PORT))
print("CONNECTED to CH9121 (UART1).")
print("=== FULL UART + ETH + MQTT BRIDGE ===\n")


# ========== CH9121 RX LOOP (Ethernet → UART → MQTT) ==========

def rx_loop():
    while True:
        try:
            data = sock.recv(1024)
            if not data:
                continue

            # Log ALL raw data received from Ethernet
            print(f"\n[ETH RX] RAW={data}")

            # Try decode as UART text
            try:
                text = data.decode(errors="ignore").rstrip()
                print(f"[UART RX] {text}")
            except Exception:
                print(f"[UART RX RAW] {data!r}")

            # Publish to MQTT
            print(f"[MQTT TX] Publishing to {TOPIC_UART_TX}: {data}")
            mqtt_client.publish(TOPIC_UART_TX, data)

        except Exception as e:
            print("[ETH RX ERROR]:", e)
            break


# Start MQTT thread
threading.Thread(target=start_mqtt, daemon=True).start()

# Start CH9121 RX thread
threading.Thread(target=rx_loop, daemon=True).start()


# ========== LOCAL TERMINAL INPUT (optional) ==========

try:
    while True:
        line = input("> ")
        if not line:
            continue

        msg = (line + "\r\n").encode("utf-8")

        # Send to UART device
        print(f"[UART TX] {line}")   # LOG UART transmit
        print(f"[ETH TX] {msg}")     # LOG Ethernet transmit
        sock.sendall(msg)

        # ALSO publish to MQTT
        print(f"[MQTT TX] Publishing terminal input to {TOPIC_UART_TX}: {msg}")
        mqtt_client.publish(TOPIC_UART_TX, msg)

except KeyboardInterrupt:
    print("\nExiting...")
finally:
    sock.close()
