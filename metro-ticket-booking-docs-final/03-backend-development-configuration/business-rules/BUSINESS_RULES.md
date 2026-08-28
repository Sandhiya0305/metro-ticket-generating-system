# Business Rules

## Auto-Generate Ticket Number

The Metro Ticket Booking flow uses a Business Rule to generate the ticket number when a booking record is created.

The generated ticket number is displayed on the confirmation page after the booking is submitted.

This keeps ticket-number creation separate from the passenger-facing form.

## Booking Automation

The booking widget performs the server-side record creation:

```text
Form Submission
      ↓
Server-side validation
      ↓
Metro Ticket Booking record initialization
      ↓
Booking record insertion
      ↓
Ticket-number Business Rule
      ↓
Confirmation page
```

## Fare Automation

The Book Ticket widget performs the implemented fare calculation using:
- Source station sequence
- Destination station sequence
- Base fare
- Rate per station
- Passenger discount
- Journey type
- Passenger count
