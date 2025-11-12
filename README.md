# FoodLoop AI

**Real-Time AI Platform for Food Waste Reduction**

FoodLoop AI is a platform that connects food donors (restaurants, grocery stores, homes) with recipients (community fridges, food banks, individuals) in Halifax to reduce food waste. The platform uses AI-powered computer vision for quality assessment, IoT sensor monitoring for food safety, and intelligent matching to facilitate donation and claiming of surplus food.

## Features

### AI-Powered Capabilities
- **Computer Vision**: Food quality inspection from uploaded images
- **Supplier Analysis**: AI-generated ratings based on reviews, certifications, and reliability metrics
- **Chatbot**: Conversational AI assistant powered by GPT-4o-mini

### Core Functionality
- **Food Listings**: Post and claim surplus food with detailed descriptions
- **Interactive Map**: Real-time view of available food donations across Halifax
- **Organization Directory**: Browse verified NGOs and food banks
- **IoT Monitoring**: Real-time temperature and humidity tracking for food safety
- **Impact Dashboard**: Community-wide statistics on food waste reduction

## Technology Stack

### Frontend
- React 18 with TypeScript
- Vite for build tooling
- Tailwind CSS with Material Design 3 principles
- shadcn/ui components

### Backend
- Node.js with Express.js
- PostgreSQL with Drizzle ORM
- Session-based authentication

### AI Services
- OpenAI GPT-4o-mini for chatbot and analysis
- Computer Vision API for food quality inspection


## Demo Credentials

| Username | Password | Type | Description |
|----------|----------|------|-------------|
| `hope_food_bank` | `demo123` | Organization | Food bank in downtown Halifax |
| `green_grocers_halifax` | `demo123` | Donor | Grocery store supplier |
| `sarah_baker` | `demo123` | Donor | Local baker supplier |
| `marios_restaurant` | `demo123` | Donor | Restaurant supplier |

## Project Structure

```
foodloop-ai/
├── client/          # Frontend React application
├── server/          # Backend Express application
├── shared/          # Shared types and schemas
└── attached_assets/ # User uploads and generated images
```


## Security

- Password hashing with bcrypt
- API rate limiting (10 requests/minute for AI endpoints)
- Input validation with Zod schemas
- SQL injection prevention via Drizzle ORM
- Session-based authentication

## Project Structure

All application files are organized in this directory for better project organization.
webiste link => https://foodloop-ai-amartyakarmakar.replit.app

