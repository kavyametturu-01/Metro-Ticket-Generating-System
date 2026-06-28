# 🚇 Metro Ticket Generating System (ServiceNow Project)

## 📌 Project Overview
The Metro Ticket Generating System is a ServiceNow-based application designed to digitize metro ticket booking and entry validation. Users can book tickets by selecting source and destination stations, and the system generates a **unique QR code ticket** containing all journey details. This QR code is used for **automatic verification at metro gate entry points**.

This project improves commuter convenience, reduces manual ticket checking, and enables a fast, secure, and paperless metro travel experience.

---

## 🎯 Objectives
- Digitize metro ticket booking process
- Automate fare calculation based on stations
- Generate QR-based digital tickets
- Enable fast entry validation at metro gates
- Store booking records in ServiceNow database

---

## ⚙️ Key Features
- 📍 Source & Destination station selection
- 💰 Automatic fare calculation
- 🎟️ Unique ticket generation
- 🔳 QR code generation for each ticket
- 🚉 QR scan validation at metro gate entry
- 🗂️ Request tracking using RITM
- 🧾 Backend storage in custom Metro database table

---

## 🏗️ System Architecture
- **Service Catalog (User Interface)** → Ticket booking form  
- **Flow Designer / Business Rules** → Automation logic  
- **Custom Table (`u_metro_tickets`)** → Stores ticket data  
- **QR Code Generator Module** → Creates QR ticket  
- **Gate Scanner System** → Reads QR and validates entry  

---

## 🔄 Workflow
1. User opens Metro Ticket Service Catalog
2. Selects Source and Destination stations
3. Submits request
4. System processes request:
   - Calculates fare
   - Generates ticket record
   - Creates unique QR code with ticket details
5. User receives QR-based digital ticket
6. At metro gate:
   - QR code is scanned
   - System verifies ticket validity
   - Entry is allowed or denied based on status

---

## 🔳 QR Code Details
The QR code contains:
- Passenger Name / ID
- Source Station
- Destination Station
- Fare
- Ticket ID / RITM Number
- Validity Status
- Timestamp

---

## 🗃️ Database Structure

**Table: `u_metro_tickets`**

| Field Name        | Type        | Description                  |
|------------------|------------|------------------------------|
| u_source         | String     | Starting station             |
| u_destination    | String     | Ending station               |
| u_fare           | Currency   | Calculated fare              |
| u_ticket_id      | String     | Unique ticket ID             |
| u_qr_code        | Image/Text | Generated QR code           |
| u_status         | String     | Ticket status                |
| u_created_on     | Date/Time  | Booking timestamp            |

---

## 🧠 Technologies Used
- ServiceNow Platform
- Service Catalog
- Flow Designer
- Business Rules
- Client Scripts
- Custom Tables
- JavaScript (ServiceNow scripting)
- QR Code Generator (integration/logic)

---

## 🚧 Challenges Faced
- Mapping catalog variables to backend table
- Generating QR dynamically with full ticket data
- Ensuring QR validation at gate entry simulation
- Flow integration and debugging
- Displaying request data correctly in tables

---

## 📈 Future Enhancements
- AI-based crowd prediction for metro stations
- Real-time train tracking system
- Mobile QR ticket wallet
- Online payment integration
- Smart gate automation with IoT sensors

---

## 👩‍💻 Developed By
**Kavya Metturu**  
B.Tech CSE (AIML) Student  
Aditya Institute of Technology and Management  

---

## 📌 Note
This project is developed for academic and demonstration purposes using the ServiceNow platform.
