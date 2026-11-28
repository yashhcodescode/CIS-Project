# 💧 Water Tank Level Monitoring for Villages using LoRaWAN

An automated system that monitors village water tank levels and controls pumps using **LoRaWAN** and **AWS IoT**.

## Problem
Village water tanks often run dry or overflow because pumps are operated manually.

## Solution
An ultrasonic sensor measures the water level and sends it over LoRaWAN to AWS. The cloud decides when to switch the pump on or off, schedules pump timings, and sends alerts.

## How It Works
```
Sensor (JSN-SR04T) → ESP32 / Raspberry Pi → LoRa SX1276 → AWS IoT Core for LoRaWAN
→ AWS IoT Core (MQTT, X.509) → IoT Rule → Lambda → DynamoDB → SNS / S3 / EventBridge
Monitoring: Amazon CloudWatch
```

## Hardware
- Ultrasonic sensor JSN-SR04T
- LoRa SX1276
- ESP32 / Raspberry Pi

## AWS Services
- AWS IoT Core and IoT Core for LoRaWAN
- AWS Lambda
- Amazon DynamoDB
- Amazon SNS
- Amazon S3
- Amazon EventBridge
- Amazon CloudWatch

## Team (Team 03, Section 06)
- M. Yashwant raj (2520030181)
- K. Rithwik (2520030428)
- Aniketh Pani (2520030184)

**Guide:** G. Ravindra Babu, Asst. Professor, CSE

*Course: Cloud Infrastructure and Services (25CS2206E), A.Y. 2026-2027*
