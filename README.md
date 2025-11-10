# AI Engineer Challenge: Property Rental/Relocation App

## Overview

This challenge is designed to assess your abilities as an AI Engineer. You will build a property rental/relocation application using Django (backend) and Next.js (frontend). These technology choices are **hard requirements** as they represent our current tech stack.

## Objective

Build a functional property rental/relocation application that allows users to search, filter, and view property listings with advanced features including calendar availability, geolocation, and dynamic pricing.

## Technology Stack (Required)

- **Backend**: Django (Python)
- **Frontend**: Next.js (React/TypeScript)

## Core Requirements

### Search Page Features

Your search page must include the following features:

1. **Calendar Integration**
   - Display property availability
   - Allow date range selection for bookings
   - Show blocked/unavailable dates

2. **Filtering System**
   - Filter by property type (apartment, house, condo, etc.)
   - Filter by price range
   - Filter by number of bedrooms/bathrooms
   - Filter by amenities
   - Filter by location/area
   - Any other relevant filters you deem necessary

3. **Geolocation**
   - Display properties on a map
   - Filter/search by location
   - Show distance from a point of interest
   - Location-based search functionality

4. **Dynamic Pricing**
   - Display pricing based on selected dates
   - Show seasonal/date-based price variations
   - Calculate total cost for selected date ranges

5. **Property Listings**
   - Display property cards with images
   - Show key property information
   - Link to detailed property pages

## Sample Data

A SQLite database file (`sample-data.db`) is provided with approximately 100 mock properties. The database schema includes:

- Property details (name, description, type, etc.)
- Location information (address, coordinates, city, country)
- Pricing information (base price, seasonal pricing)
- Availability/booking data
- Amenities and features
- Images/media references

You are free to examine the database structure and use it as needed for your implementation.

## Implementation Freedom

While the technology stack is fixed, you have complete freedom to:

- Choose your Django architecture patterns (MVC, REST API, GraphQL, etc.)
- Select libraries and frameworks (Django REST Framework, Django Ninja, etc.)
- Implement frontend patterns (components, state management, etc.)
- Use any UI libraries or frameworks (Tailwind, Material-UI, shadcn/ui, etc.)
- Design the database schema and models
- Implement authentication if needed
- Add any additional features you think would enhance the application

## Deliverables

1. **Working Application**
   - Functional Django backend with API endpoints
   - Functional Next.js frontend with search and filtering
   - All core features implemented

2. **Code Quality**
   - Clean, well-structured code
   - Proper error handling
   - Comments where necessary
   - Follow best practices for both Django and Next.js

3. **Documentation**
   - README.md with setup instructions
   - API documentation (if applicable)
   - Brief explanation of architectural decisions

## Getting Started

1. Set up your Django backend
2. Set up your Next.js frontend
3. Load the sample data from `sample-data.db`
4. Implement the required features
5. Test your implementation

## Evaluation Criteria

Your solution will be evaluated on:

- **Functionality**: All core features working correctly
- **Code Quality**: Clean, maintainable, well-structured code
- **Architecture**: Thoughtful design decisions and patterns
- **User Experience**: Intuitive and responsive interface
- **Completeness**: Fully working application with all requirements met

## Questions?

Feel free to make reasonable assumptions and document them. Focus on demonstrating your skills in building a complete, working application.

Good luck!

