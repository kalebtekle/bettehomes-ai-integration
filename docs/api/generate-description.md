# Generate Property Description

## Endpoint
POST /api/ai/generate-description

## Headers
- Content-Type: application/json
- Authorization: Bearer <SERVICE_TOKEN>

## Request Body
```json
{
  "listing_id": "abc123",
  "title": "Modern 2 Bedroom Apartment",
  "property_type": "Apartment",
  "location": {
    "city": "Addis Ababa",
    "area": "Bole"
  },
  "price": 120000,
  "features": ["Balcony", "Parking"],
  "language": "en"
}