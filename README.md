# 🚪 Zero Trust Smart Door Lock Access System

An enterprise-grade IoT access control system built to demonstrate **Zero Trust Architecture**. This project eliminates the vulnerabilities of traditional single-factor RFID doors by enforcing linked dual-authentication, Mutual TLS (mTLS) network encryption, and active intrusion detection. 

## 🛡️ Core Security Features

* **Transport Layer Security (mTLS):** Custom X.509 Certificate Authority (`ca.crt`) validates mutual certificates between the ESP32 controller and Node.js HTTPS backend, rejecting unauthorized network devices at the TLS handshake.
* **Multi-Factor Physical & Mobile Authentication:** Combines 13.56 MHz RFID card verification (`MFRC522`) with real-time out-of-band **Telegram 2FA** approval and linked card-to-token pairing validation.
* **Three-Tier Least-Privilege RBAC:**
  * `Super_Admin`: Full web dashboard access, audit log verification, and credential governance (blocked from web self-provisioning to prevent privilege escalation).
  * `Standard_User`: Permanent physical door access with linked Telegram 2FA and self-service `/lostmode`.
  * `Guest`: Time-limited access passes governed by automatic `expires_at` database enforcement.
* **Dual-OTP User Enrollment:** Requires simultaneous 6-digit Telegram OTP confirmations from both the `Super_Admin` (authorization) and the prospective user (proof of possession) within a 3-minute TTL before committing records to MySQL.
* **OTP-Protected Lost Mode & Self-Service Freeze:**
  * Cardholders can instantly suspend their own lost/stolen card via the `/lostmode` Telegram command.
  * Suspending a `Super_Admin` account or reactivating any `SUSPENDED` credential requires an additional **Owner Telegram OTP** challenge.
* **Tamper-Evident SHA-256 Audit Chain:** Every administrative action is logged in `Admin_Audit_Logs` with cryptographic `prev_hash` and `record_hash` links, verifiable with one click on the dashboard.
* **Hardware Brute-Force Lockdown:** Three consecutive invalid or unregistered RFID swipes trigger a 60-second physical lockout, active buzzer alarm, and instant Telegram alert with a remote alarm kill-switch.

## 🛠️ Technology Stack

* **Hardware:** ESP32 Microcontroller, MFRC522 RFID Reader (13.56 MHz), SG90 Servo Motor, 16x2 I2C LCD, 5V High-Capacity Powerbank, Custom PVC Enclosure.
* **Backend:** Node.js, Express.js.
* **Database:** MySQL (Relational schema for Users, RFID Cards, Digital Tokens, and Access Logs).
* **Frontend:** Custom HTML/CSS/JS (HTTP Basic Authentication, live DOM updates via async fetch).
* **External API:** Telegram Bot API (for digital token prompts and emergency security alerts).
* **Embedded Firmware:** C++ (Arduino IDE), ESP32, `WiFiClientSecure` (mTLS), `WiFiMulti`, MFRC522 SPI, I2C LCD, Servo Actuatr 
* **Backend & Security:** Node.js, Express, OpenSSL (X.509 PKI), `crypto` (SHA-256 & CSPRNG OTP), `node-telegram-bot-api` 
* **Database:** MySQL (`Users`, `RFID_Cards`, `Digital_Tokens`, `User_Pairing`, `Access_Logs`, `Admin_Audit_Logs`) 
* **Admin Control Plane:** HTML5, CSS3, Vanilla JavaScript, HTTP Basic Auth, Auto-Lock Session Timeout 

## Setup & Configuration

1. **Database Setup:** Import `database/schema.sql` into MySQL to create the 6 relational tables.
2. **Generate mTLS Certificates:** Use OpenSSL to generate your local CA, server certificate/key, and ESP32 client certificate/key inside `certs/`.
3. **Configure Environment Variables:** Copy `.env.example` to `.env` and populate your `TELEGRAM_BOT_TOKEN`, `ADMIN_CHAT_ID`, and MySQL credentials.
4. **Install & Run Backend:**
   ```bash
   npm install
   node server.js

## 🔒 Security Notice for this Repository
*As a cybersecurity best practice, all cryptographic private keys (`.key`), CA certificates (`.crt`), environmental variables (`.env`), and live API tokens have been strictly excluded from this public repository. The uploaded source code contains sanitized placeholder variables for portfolio demonstration purposes.*

### 📸 System Screenshots


#### 1. Web Dashboard Interface
**Live Access Logs & Intrusion Detection**

<img width="675" height="397" alt="front" src="https://github.com/user-attachments/assets/795f74d9-c5ce-4bcf-9d4d-0891cd11a75c" />
<img width="820" height="555" alt="code dash" src="https://github.com/user-attachments/assets/f53b4c36-f25d-49c5-af26-d5abff7dc44d" />
<img width="822" height="522" alt="code dash 2" src="https://github.com/user-attachments/assets/2cf22cb2-06ad-4278-9b1e-fb669e039fa5" />


**Secure Sign-In Page**

<img width="504" height="418" alt="pass" src="https://github.com/user-attachments/assets/f2bb1b33-a9b5-4240-a7ab-73ca8d896f4a" />


**User Registration (Pairing RFID & Digital Token)**

<img width="575" height="406" alt="register" src="https://github.com/user-attachments/assets/a24db62a-8aaf-493c-9d73-49fd0beb436d" />
<img width="824" height="549" alt="code reg" src="https://github.com/user-attachments/assets/dfe34dd8-c3a8-4b36-b45c-c12c6ff78fc2" />
<img width="826" height="548" alt="code reg 2" src="https://github.com/user-attachments/assets/3a56fff8-730c-4d15-8a9d-2dd9a82e89e6" />



**Credential Management (Active / Lost Mode)**

<img width="678" height="196" alt="lost" src="https://github.com/user-attachments/assets/50784951-53f4-4420-acfb-5d5479cd5ad4" />



**2. Real-Time Telegram 2FA Alerts**
*Access Granted & Denied Logs:*

<img width="277" height="475" alt="tele" src="https://github.com/user-attachments/assets/4c08f6e7-1688-408f-995a-53b5b9ff0f6b" />



*Security Lockdown (Brute Force Attack Detected):*

<img width="315" height="370" alt="brute" src="https://github.com/user-attachments/assets/51d68fb4-fbc3-4340-a6c3-982dc7f4f0ce" />



**3. Backend Server Status**
*Node.js mTLS Server & MySQL Connection:*

<img width="675" height="142" alt="server" src="https://github.com/user-attachments/assets/a19917dd-b352-447b-830f-7fea7b0ffee3" />
<img width="808" height="552" alt="code node" src="https://github.com/user-attachments/assets/465e8004-2df8-4551-aa9a-615e019df0fb" />
<img width="808" height="532" alt="code node 2" src="https://github.com/user-attachments/assets/14282de7-6ce1-4268-b8c8-49bf1834255b" />
<img width="883" height="454" alt="sql" src="https://github.com/user-attachments/assets/0d489915-2c47-466c-9972-8986ae30b63d" />
<img width="883" height="424" alt="sql 2" src="https://github.com/user-attachments/assets/485b6c42-8f49-432b-88e7-4ffe5b491a68" />






