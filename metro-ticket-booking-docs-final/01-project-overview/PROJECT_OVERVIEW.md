# Project Overview

## Project

**Metro Ticket Booking**

## Platform

**ServiceNow — Scoped Application + Service Portal**

## Objective

Provide a digital metro-ticket booking flow through which a passenger can select a route, enter journey details, receive a dynamically calculated fare, create a ticket booking, and obtain a QR code linked to the ticket view page.

## Implemented Flow

1. Passenger opens the Metro Ticket Booking portal.
2. Source and destination stations are selected.
3. The booking page opens with the selected route pre-filled.
4. Passenger count, journey type, and passenger type are selected.
5. Fare is calculated dynamically.
6. Travel date, payment mode, mobile number, and email are entered.
7. The booking is submitted.
8. A booking record is created.
9. A Business Rule generates the ticket number.
10. The confirmation page displays the ticket details and QR code.
11. The QR code links to the Ticket View page.

## Fare Model

The implemented fare calculation uses station sequence numbers.

```text
Fare = Base Fare + (Station Difference × Rate Per Station)
```

Configured values:

- Base fare: ₹15
- Rate per station: ₹8

Passenger-type discounts are then applied according to the Passenger Type records.

For a return journey, the calculated single-journey fare is multiplied by two.

## Application Components

The application uses:
- Custom Service Portal pages
- Custom Service Portal widgets
- Custom tables
- Server-side widget scripts
- Client-side widget controllers
- A Business Rule for ticket-number generation

## Implemented Scope

The completed scope represented by this repository ends at QR-code generation and the linked Ticket View page.
