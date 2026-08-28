# Metro Ticket Booking — ServiceNow Scoped Application

A digital metro ticket booking application built as a scoped application on ServiceNow.

The completed implementation covers:
- Route selection through a custom Service Portal
- Ticket booking through a custom booking widget
- Dynamic fare calculation using station sequence numbers
- Passenger-type discounts
- Booking record creation
- Automatic ticket-number generation through a Business Rule
- Ticket confirmation with a QR code
- A ticket-view page opened from the QR code

The implemented flow ends with QR-code generation and the corresponding ticket-view link.

## Application Flow

```text
Landing Page
    ↓
Select Source & Destination
    ↓
Book Ticket
    ↓
Dynamic Fare Calculation
    ↓
Submit Booking
    ↓
Ticket Record Created
    ↓
Ticket Number Generated
    ↓
Confirmation Page
    ↓
QR Code
    ↓
Ticket View Page
```

## Repository Structure

```text
metro-ticket-booking-docs/
├── 01-project-overview/
│   └── PROJECT_OVERVIEW.md
├── 02-requirement-analysis-planning/
│   └── REQUIREMENTS.md
├── 03-backend-development-configuration/
│   ├── README.md
│   ├── tables/
│   │   └── DATA_ARCHITECTURE.md
│   └── business-rules/
│       └── BUSINESS_RULES.md
├── 04-ui-ux-development/
│   ├── README.md
│   └── widgets/
│       ├── metro-landing-hero/
│       │   └── README.md
│       ├── metro-book-ticket/
│       │   └── README.md
│       └── metro-confirmation/
│           └── README.md
└── 05-final-documentation/
    ├── README.md
    └── DEMO_FLOW.md
```

## Implemented ServiceNow Artifacts

| Area | Artifact |
|---|---|
| Application | Metro Ticket Booking |
| Scope | `x_1989394_metro_0` |
| Service Portal | `/metro` |
| Landing Page | `metro_home` |
| Booking Page | `book_metro_ticket` |
| Confirmation Page | `metro_confirmation` |
| Ticket View Page | `metro_ticket_view` |
| Landing Widget | Metro Landing Hero |
| Booking Widget | Metro Book Ticket |
| Confirmation Widget | Metro Confirmation |
| Ticket View Widget | Metro Ticket Details |
| Station table | `x_1989394_metro_0_station_details` |
| Passenger Type table | `x_1989394_metro_0_passenger_type` |
| Booking table | `x_1989394_metro_0_metro_ticket_booking` |
| Ticket-number automation | Auto-Generate Ticket Number Business Rule |

## Scope Boundary

This documentation describes only the implemented application flow. It does not include ACLs, payment-gateway integration, or ticket-validation workflows.
