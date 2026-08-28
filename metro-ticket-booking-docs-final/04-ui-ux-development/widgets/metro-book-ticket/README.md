# Metro Book Ticket

## Purpose

Provides the main ticket-booking form and the fare calculation logic.

## Inputs

- Starting station
- Destination station
- Number of passengers
- Journey type
- Passenger type
- Travel date
- Payment mode
- Mobile number
- Email

## Fare Calculation

The widget sends the selected booking values to its server-side script.

```text
Source Sequence
       +
Destination Sequence
       ↓
Station Difference
       ↓
Base Fare + Station Rate
       ↓
Passenger Discount
       ↓
Journey Type
       ↓
Passenger Count
       ↓
Final Fare
```

## Validation

The booking flow includes:
- Required-field validation
- Same-station validation
- Past-date validation
- Fare availability validation

Travel-date validation is performed both in the client-side form and again on the server before the booking record is inserted.

## Booking Creation

On submission, the server-side script creates a record in the Metro Ticket Booking table. The resulting record identifier is then passed to the confirmation page.
