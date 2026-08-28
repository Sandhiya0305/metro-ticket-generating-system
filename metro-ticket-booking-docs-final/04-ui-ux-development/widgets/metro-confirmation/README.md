# Metro Confirmation

## Purpose

Displays the ticket created by the booking flow and generates the QR code used to open the ticket view.

## Displayed Information

- Ticket number
- Source
- Destination
- Journey type
- Fare
- Ticket status
- QR code

## QR Generation Flow

```text
Booking Record
      ↓
Ticket Record Identifier
      ↓
ServiceNow Instance URL
      +
Ticket View Page ID
      +
Ticket Identifier
      ↓
QR Data
      ↓
QR Image
```

The QR data is constructed dynamically from the ServiceNow instance URL and the ticket identifier.

The QR image is generated from that URL and displayed on the confirmation page.
