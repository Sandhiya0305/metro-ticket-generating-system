# Demo Flow

## 1. Introduction

Introduce the Metro Ticket Booking scoped ServiceNow application and its purpose.

## 2. Passenger Booking

Demonstrate:

1. Open `/metro`.
2. Select source station.
3. Select destination station.
4. Click **Search & Book**.
5. Show the booking page with the selected stations pre-filled.
6. Select passenger count, journey type, and passenger type.

## 3. Fare Automation

Demonstrate the fare changing when:
- Passenger type changes
- Journey type changes
- Passenger count changes

Explain that the fare uses station sequence numbers, a base fare of ₹15, a rate of ₹8 per station, and the configured passenger discount.

## 4. Booking and QR

1. Select travel date.
2. Select payment mode.
3. Enter mobile number and email.
4. Click **Book Ticket**.
5. Show the generated ticket number and confirmation details.
6. Show the QR code.
7. Scan the QR code.
8. Show the corresponding Ticket View page.

## 5. Technical Explanation

Show only the main implementation points:

### Book Ticket Widget
Explain the server-side fare calculation and booking record creation.

### Business Rule
Show the automatic ticket-number generation.

### Confirmation Widget
Show how the ticket identifier is combined with the ServiceNow instance URL and Ticket View page to form the QR data.

## Demo Narrative

```text
User Action
   ↓
Widget Controller
   ↓
Server-side Script
   ↓
ServiceNow Data
   ↓
Automation
   ↓
Confirmation
   ↓
QR Code
```

The demo ends after the QR code and its linked ticket view have been demonstrated.
