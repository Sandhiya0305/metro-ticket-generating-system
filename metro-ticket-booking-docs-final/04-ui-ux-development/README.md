# UI/UX Development

The passenger-facing experience is implemented as a custom Service Portal.

## Portal

**URL:** `/metro`

## Pages

| Page | Page ID | Purpose |
|---|---|---|
| Landing | `metro_home` | Route selection |
| Book Ticket | `book_metro_ticket` | Booking form and fare calculation |
| Confirmation | `metro_confirmation` | Ticket details and QR code |
| Ticket View | `metro_ticket_view` | Ticket details opened from QR |

## Navigation

```text
/metro
  ↓
metro_home
  ↓
book_metro_ticket
  ↓
metro_confirmation
  ↓
metro_ticket_view
```

The landing page passes the selected station identifiers to the booking page so the route is pre-filled.
