# Data Architecture

## 1. Station Details

**Table:** `x_1989394_metro_0_station_details`

| Field | Purpose |
|---|---|
| Station Name | Station display name |
| Station Code | Unique station code |
| Line | Metro line |
| Sequence Number | Used by fare calculation |
| Is Interchange | Identifies interchange stations |
| Status | Active/inactive station state |

The sequence number is the key value used to calculate the station difference between source and destination.

## 2. Passenger Type

**Table:** `x_1989394_metro_0_passenger_type`

| Field | Purpose |
|---|---|
| Type Name | Passenger category |
| Discount Percent | Discount applied during fare calculation |

Configured passenger categories include Adult, Child, Senior Citizen, and Student.

## 3. Metro Ticket Booking

**Table:** `x_1989394_metro_0_metro_ticket_booking`

| Field | Purpose |
|---|---|
| Ticket Number | Automatically generated ticket identifier |
| Requester | User creating the booking |
| Source Station | Selected source |
| Destination Station | Selected destination |
| Journey Type | Single or Return |
| No. of Passengers | Number of passengers |
| Passenger Type | Selected passenger category |
| Fare Amount | Calculated booking fare |
| Payment Mode | Selected payment method |
| Payment Mode — Other | Custom payment mode when applicable |
| Email | Booking email |
| Mobile Number | Booking mobile number |
| Payment Status | Booking payment status field |
| Ticket Status | Booking status |
| Booking DateTime | Booking creation time |
| Validity Expiry | Ticket validity field |

## Data Relationship

```text
Station Details ──────┐
                      ├──→ Metro Ticket Booking
Passenger Type ───────┘
```
