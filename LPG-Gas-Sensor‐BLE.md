LPG Gas Sensor - BLE Scanning System

        Welcome to the LPG Gas Sensor BLE Scanning project! This system enables wireless configuration and monitoring of LPG gas sensors using BLE technology, providing fast and secure data transmission without manual setup.

Overview

        This project integrates an LPG Gas Sensor with BLE (Bluetooth Low Energy) for configuration and monitoring and Bluetooth Low Energy (BLE) functionality on an ESP32 microcontroller. The sensor device shares configuration data using BLE.  It is designed to scan for BLE devices, receive notifications from specific characteristics.

Features

        Scan for nearby BLE devices

        Connect to target BLE device by MAC address

        Subscribe to notifications on a specific characteristic (e.g., UUID FFF1)

        Parse and display received sensor data (e.g., gas level, temperature)

        Print data to Serial Monitor

Software required 
        
        Arduino

Hardware Required 

        ESP32
        Gas level sensor


How It Works

        BLE Scanning
            1.ESP32 scans for nearby BLE devices.

        Target MAC Detection
            2.Matches a specific MAC address (e.g., A4:C1:38:F3:C0:94).

        Notification Subscription
            3.Connects to FFF0 service and FFF1 characteristic.

        Data Handling
            4.Parses received data like M:0214_0214@0216_010 and converts to sensor values.

        Display Output
            5.Prints sensor percentage and status over Serial.

Example BLE Notification Format

        M:0214_0214@0216_010


           0214_0214 → Raw value (interpreted as 30% gas level)

           @0216_010 → May include timestamp or other flags


Arduino Code


        #include <BLEDevice.h>
        #include <BLEUtils.h>
        #include <BLEClient.h>
        #include <BLEAddress.h>
        #include <BLERemoteService.h>
        #include <BLERemoteCharacteristic.h>

        static BLEAddress targetAddress("A4:C1:38:F3:C0:94");  // your device MAC
        static BLEClient* pClient;
        static BLERemoteCharacteristic* pRemoteChar;
        bool deviceConnected = false;

        #define RAW_MIN 100
        #define RAW_MAX 400

        void notifyCallback(BLERemoteCharacteristic* pChar, uint8_t* data, size_t length, bool isNotify) {
          Serial.println("🔔 Notification received!");
          Serial.print("UUID: ");
          Serial.println(pChar->getUUID().toString().c_str());

          String msg = String((char*)data);
          Serial.println("Value: " + msg);

 
          if (msg.startsWith("M:")) {
            msg.remove(0, 2); // remove "M:"
            int atIdx = msg.indexOf('@');
            if (atIdx != -1) {
              String beforeAt = msg.substring(0, atIdx); // 0214_0214
              int usIdx = beforeAt.indexOf('_');
              if (usIdx != -1) {
                String gasStr = beforeAt.substring(usIdx + 1); // 0214
                int gasVal = gasStr.toInt();
                int pct = map(gasVal, RAW_MIN, RAW_MAX, 0, 100);
                pct = constrain(pct, 0, 100);

                Serial.print(" Gas Level: ");
                Serial.print(pct);
                Serial.println("%");
              }
            }
          }
        }

        void connectToServer() {
          pClient = BLEDevice::createClient();
          Serial.println("🔗 Connecting to device...");
          pClient->connect(targetAddress);

          BLERemoteService* pService = pClient->getService("FFF0");
          if (pService == nullptr) {
            Serial.println(" Service FFF0 not found");
            return;
          }

          pRemoteChar = pService->getCharacteristic("FFF1");
          if (pRemoteChar == nullptr || !pRemoteChar->canNotify()) {
            Serial.println(" FFF1 characteristic not found or cannot notify");
            return;
          }

          pRemoteChar->registerForNotify(notifyCallback);
          deviceConnected = true;
          Serial.println("📶 Notification subscription set.");
        }

        void setup() {
          Serial.begin(115200);
          Serial.println("BLE Notification Receiver");
          BLEDevice::init("");
          connectToServer();
        }

        void loop() {
          if (!deviceConnected) {
            Serial.println("🔄 Trying to reconnect...");
            connectToServer();
          }
          delay(5000);
        }




