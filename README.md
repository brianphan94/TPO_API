# Travel Plan Organizer – API (Postman Collection)

## Overview
Contains Postman collection and environment for testing all API endpoints for Travel Plan Organizer project.

## Files
- `TPO_SchemaAligned.postman_collection.json` – Full set of CRUD endpoints for trips, members, bookings, participants, and payments.
- `TPO_SchemaAligned.postman_environment.json` – Environment variables (base URL, tokens, IDs).

## Importing into Postman
1. Open [Postman Web](https://web.postman.co/).
2. Click **Import** → **Upload Files** → select both `.json` files.
3. Choose **Environment: "Travel Plan Organizer – Schema Env"**.
4. Set `base_url` (e.g., `http://localhost:5000`) and `token` if authentication is required.
5. Send the `GET /health` request to confirm connection.
