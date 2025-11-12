# FoodLoop AI - Instructions

## Overview

FoodLoop AI is a real-time platform that reduces food waste by connecting food donors with recipients in Halifax. The platform uses AI-powered computer vision for quality assessment, IoT sensor monitoring for food safety, and intelligent matching to facilitate donation and claiming of surplus food.

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- PostgreSQL database

### Setup Instructions

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Database Setup**
   ```bash
   npm run db:push
   npm run db:seed
   ```

3. **Run the Application**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5000`

## Demo Credentials

| Username | Password | Type | Description |
|----------|----------|------|-------------|
| `hope_food_bank` | `demo123` | Organization | Food bank in downtown Halifax |
| `green_grocers_halifax` | `demo123` | Donor | Grocery store supplier |
| `sarah_baker` | `demo123` | Donor | Local baker supplier |
| `marios_restaurant` | `demo123` | Donor | Restaurant supplier |

## Key Features

### 1. Food Listings & Map View

**Post Food Donations:**
1. Click the **"Post Food"** button in the header
2. Fill in the form:
   - Food Title
   - Quantity
   - Location
   - Expiry Date
   - Upload Image (optional, for AI quality inspection)
3. Click **"Post Food"** to submit

**Browse Available Food:**
- **List View**: Grid of food cards showing title, quantity, location, freshness score
- **Map View**: Interactive map with pinned locations of available food
  - Food bank locations marked with special icons
  - Community fridge locations displayed
  - Active food listings shown on the map

**Claim Food:**
- Click **"Claim Food"** on any listing to reserve it
- Status updates to "Claimed" automatically

### 2. AI Quality Inspection

**Computer Vision Analysis:**
- Upload food images to get instant AI quality assessment
- AI analyzes:
  - Defects detected
  - Color changes
  - Bruising levels
  - Packaging condition
  - Estimated shelf life
  - Overall confidence score

**View Results:**
- Navigate to the AI Quality Inspection section on the homepage
- See sample analysis with visual indicators
- Upload your own photos for real-time analysis

### 3. Top Organizations & Supplier Ratings

**Browse Organizations:**
1. Click **"Top Organizations"** in the navigation
2. View grid of Halifax NGOs and food banks
3. See verification status and organization types

**View Organization Details:**
1. Click on any organization card
2. See complete information:
   - Organization name, type, and description
   - Contact information (phone, email, website)
   - Location details
   - Verification status

**Supplier Ratings with AI Analysis:**
Each organization page shows a ranked list of trusted suppliers with:
- Overall AI rating (0-5 stars)
- Google review scores
- Food safety certification status
- Reliability and quality metrics
- Total donations and active listings

**View Full AI Analysis:**
1. On any organization detail page, scroll to the supplier roster
2. Click **"View Full AI Analysis"** button on any supplier card
3. Watch the AI animation analyze the supplier in 4 stages
4. See comprehensive results with detailed metrics and reasoning

### 4. IoT Sensor Monitoring

**Real-time Monitoring:**
- View temperature and humidity readings for food storage locations
- Sensors monitor community fridges in real-time
- Status indicators show:
  - Normal: Green (safe storage conditions)
  - Warning: Yellow (borderline conditions)
  - Alert: Red (unsafe conditions)

**Check Sensor Data:**
- Navigate to the homepage
- See the Sensor Monitor Panel showing:
  - Current temperature
  - Current humidity
  - Last update timestamp
  - Status indicator

### 5. Impact Dashboard

**Track Your Impact:**
View community-wide statistics:
- **Meals Provided**: Total meals created from rescued food
- **Pounds Saved**: Weight of food diverted from waste
- **CO₂ Prevented**: Environmental impact in pounds
- **Items Rescued**: Total food listings claimed

**Access the Dashboard:**
- Visible on the homepage below the food listings
- Real-time updates as food is posted and claimed

### 6. AI Chatbot Assistant

**Get Help:**
1. Click the **chat bubble icon** in the header
2. Ask questions about:
   - How to post or claim food
   - Food safety guidelines
   - Best practices for donation
   - Platform features and usage
3. Powered by GPT-4o-mini for intelligent responses
4. Rate limiting: 10 requests per minute per IP

## Navigation Guide

### Main Navigation Menu
- **Find Food**: Browse available food listings with map view
- **Post Food**: Upload new food donations
- **Monitor**: View IoT sensor data
- **Impact**: See impact dashboard
- **Top Organizations**: View NGOs and their supplier ratings

### Mobile Menu
- Click the **hamburger menu** (☰) on mobile devices
- Access all main navigation features
- Optimized for smaller screens

## Troubleshooting

### Common Issues

**Database Connection:**
- Ensure PostgreSQL is running
- Check `DATABASE_URL` environment variable is set
- Run `npm run db:push` to sync schema

**Missing Seed Data:**
- Run `npm run db:seed` to populate demo organizations and ratings

**AI Features Not Working:**
- Check `OPENAI_API_KEY` is configured in environment variables
- Rate limit is 10 requests/minute per IP
- Ensure images are under 4MB for quality inspection

**Map Not Showing:**
- Verify food listings have valid latitude/longitude coordinates
- Check browser console for JavaScript errors

## Environment Variables

Required environment variables:
- `DATABASE_URL` - PostgreSQL connection string
- `OPENAI_API_KEY` - OpenAI API for AI features
- `SESSION_SECRET` - Session encryption key

## Support

For issues or feature requests:
1. Check this documentation first
2. Use the AI chatbot for quick questions
3. Review the README.md for technical details
