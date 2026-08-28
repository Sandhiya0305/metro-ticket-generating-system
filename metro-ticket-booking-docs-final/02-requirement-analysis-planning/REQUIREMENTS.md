# Requirements

## Business Objective

Digitize the metro ticket-booking process through a simple browser-based ServiceNow application.

## Functional Requirements

| Requirement | Implementation |
|---|---|
| Select source station | Landing and booking widgets |
| Select destination station | Landing and booking widgets |
| Prevent same source and destination | Client/server booking logic |
| Specify passenger count | Booking widget |
| Select journey type | Single / Return |
| Select passenger type | Passenger Type table |
| Calculate fare automatically | Server-side booking widget logic |
| Apply passenger discount | Passenger Type discount configuration |
| Select travel date | Booking widget |
| Prevent past travel dates | Client and server-side validation |
| Select payment mode | Booking widget |
| Capture mobile number | Booking widget |
| Capture email | Booking widget |
| Create booking | Metro Ticket Booking table |
| Generate ticket number | Business Rule |
| Show confirmation | Confirmation widget |
| Generate QR code | Confirmation widget |
| Open ticket view from QR | Ticket View page |

## User Flow

```text
Passenger
   ↓
Route Search
   ↓
Booking Form
   ↓
Fare Calculation
   ↓
Booking Submission
   ↓
Ticket Confirmation
   ↓
QR Code
   ↓
Ticket View
```
