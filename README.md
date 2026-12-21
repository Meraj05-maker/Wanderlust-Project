# Wanderlust – Stay Listing & Discovery Platform

Wanderlust is a Full-Stack, Airbnb-inspired web application where users can explore stays, create property listings, upload photos, view locations on interactive maps, and share reviews.

The application includes authentication and authorization, allowing only listing owners to edit or delete their listings and only review authors to delete their reviews.

**Live Demo:** https://wanderlust-project-qjoq.onrender.com

## Contents

| Section | Description |
|---|---|
| [Screenshots](#screenshots) | Visual previews of the application's home page, listing details, reviews, and maps. |
| [Features](#features) | Key functionalities available to users. |
| [Tech Stack](#tech-stack) | Technologies and tools used to build the application. |
| [Environment Variables](#environment-variables) | Configuration and credentials required to run the project. |
| [Run Locally](#run-locally) | Step-by-step instructions for setting up and running the project locally. |
| [Data Models](#data-models) | Overview of the MongoDB models and their stored information. |
| [Application Routes](#application-routes) | Main API routes, their purposes, and access permissions. |
| [Project Structure](#project-structure) | Overview of the folder organization and MVC architecture. |
| [Future Improvements](#future-improvements) | Planned features and enhancements. |
| [Author](#author) | Project developer and GitHub profile. |

## Screenshots

### Home Page
![Wanderlust Home Page](https://github.com/user-attachments/assets/42ecdad8-6233-43e7-874c-8587fa905564)

### Listing Details
<img width="1920" height="919" alt="image" src="https://github.com/user-attachments/assets/84b7f1bd-5ada-41b4-8645-fe65c991b3e9" />


### Reviews and Interactive Map
![Wanderlust Reviews and Map](https://github.com/user-attachments/assets/189ff5ed-8327-4b77-8257-be9b24da4e39)

## Features

- **User Authentication:** Sign up, log in, and log out using Passport.js.
- **Session Management:** Users are redirected to their originally requested page after logging in.
- **Property Listings:** Create, view, edit, and delete property listings.
- **Image Uploads:** Upload and store property images using Cloudinary.
- **Interactive Maps:** Display property locations using Mapbox and geocoding.
- **Reviews:** Add reviews with 1–5 star ratings and comments.
- **Authorization:** Only listing owners can edit or delete their listings, and only review authors can delete their reviews.
- **Tax Toggle:** Display an 18% GST note alongside listing prices.
- **Validation and Error Handling:** Server-side validation using Joi, flash messages, and custom error handling.
- **Responsive UI:** Responsive layouts built with Bootstrap 5.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | EJS, ejs-mate, Bootstrap 5, CSS, JavaScript |
| Backend | Node.js, Express.js 5 |
| Database | MongoDB Atlas, Mongoose |
| Authentication | Passport.js, express-session, connect-mongo |
| Validation | Joi |
| Image Storage | Cloudinary |
| Maps and Geocoding | Mapbox |
| Deployment | Render |

## Environment Variables

Create a `.env` file in the root directory and configure the following environment variables:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_public_token
```

**Important:** Replace the placeholder values with your own credentials. Never commit your actual `.env` file or expose API secrets on GitHub.

## Run Locally

### Prerequisites

- Node.js 24.x
- npm
- MongoDB Atlas account
- Cloudinary account
- Mapbox access token

### Installation

**1. Clone the repository:**

```bash
git clone https://github.com/Meraj05-maker/Wanderlust-Project.git
```

**2. Navigate to the project directory:**

```bash
cd Wanderlust-Project
```

**3. Install dependencies:**

```bash
npm install
```

**4. Create and configure the `.env` file** with the required environment variables.

**5. Start the application:**

```bash
node app.js
```

**6. Open your browser and visit:**

```text
http://localhost:8080/listings
```

## Data Models

The application uses three main MongoDB models:

- **User:** Stores user information, including email, username, and securely hashed password.
- **Listing:** Stores property details such as title, description, image, price, location, country, map coordinates, owner, and reviews.
- **Review:** Stores review details, including rating, comment, date, and author.

Deleting a listing also deletes its associated reviews.

## Application Routes

| Method | Route | Purpose | Access |
|---|---|---|---|
| GET | `/listings` | View all listings | Public |
| GET | `/listings/:id` | View listing details | Public |
| GET | `/listings/new` | Display new listing form | Logged in |
| POST | `/listings` | Create a listing | Logged in |
| GET | `/listings/:id/edit` | Display edit form | Listing owner |
| PUT | `/listings/:id` | Update a listing | Listing owner |
| DELETE | `/listings/:id` | Delete a listing | Listing owner |
| POST | `/listings/:id/reviews` | Add a review | Logged in |
| DELETE | `/listings/:id/reviews/:reviewId` | Delete a review | Review author |
| GET, POST | `/signup` | Register a new user | Public |
| GET, POST | `/login` | User login | Public |
| GET | `/logout` | Log out | Public |

## Project Structure

The application follows the MVC (Model-View-Controller) architecture.

```text
Wanderlust-Project/
│
├── controllers/     # Application request logic
├── models/          # Mongoose database models
├── routes/          # Express routes
├── views/           # EJS templates
├── public/          # CSS and client-side JavaScript
├── utils/           # Utility functions and error helpers
├── init/            # Sample data and database initialization
├── app.js           # Application entry point
├── middleware.js    # Authentication and authorization middleware
├── schema.js        # Joi validation schemas
└── cloudConfig.js   # Cloudinary configuration
```

## Future Improvements

- Implement destination search and category filters.
- Add a booking and payment system.
- Introduce wishlist functionality.


## Author

**Syed Meraj Hussain**

Full-Stack Developer | Node.js, Express.js, MongoDB

- **GitHub:** https://github.com/Meraj05-maker
