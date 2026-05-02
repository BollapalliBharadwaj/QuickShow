# quickshow

quickshow is a modern, full-stack web application built with the MERN stack for browsing movies, booking seats, and managing shows. It features an interactive UI for seat selection, user authentication, and a dedicated admin dashboard for show and booking management.

## Features

- **User Authentication**: Secure sign-up and login utilizing JSON Web Tokens (JWT).
- **Movie Browsing**: View a catalog of movies with detailed information, genres, and synopses powered by TMDB.
- **Interactive Seat Booking**: Dynamic seat layout interface allowing users to select and book seats for specific dates and showtimes.
- **User Dashboard**: Dedicated spaces for users to track "My Bookings" and manage "Favorite" movies.
- **Admin Dashboard**: Specialized access control for administrators to add new shows, list existing shows, and view all system bookings.
- **Responsive Design**: A sleek, modern UI built with Tailwind CSS that works seamlessly across devices.

## Tech Stack

### Frontend
- **React.js** (v19)
- **Vite** (Build Tool)
- **Tailwind CSS** (Styling)
- **React Router** (Navigation)
- **React Hot Toast** (Notifications)
- **Lucide React** (Icons)

### Backend
- **Node.js & Express.js**
- **MongoDB & Mongoose** (Database)
- **JWT & BcryptJS** (Authentication & Security)
- **Cloudinary** (Media storage)
- **Nodemailer** (Email communications)
- **Axios** (API requests)

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your local machine.
- A [MongoDB](https://www.mongodb.com/) database (local or Atlas).
- A [TMDB API Key](https://www.themoviedb.org/documentation/api) for fetching movie data.

### Installation

1. **Clone the repository** (or download the source code).
   ```bash
   git clone <repository-url>
   cd QuickShow-Modified
   ```

2. **Install Server Dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install Client Dependencies**
   ```bash
   cd ../client
   npm install
   ```

### Environment Variables

You need to create a `.env` file in the `server` directory and add the following variables:

```env
# Database
MONGODB_URI=your_mongodb_connection_string

# JWT Auth
JWT_SECRET=your_jwt_secret_key
ADMIN_EMAIL=your_admin_email_address

# Movie Data
TMDB_API_KEY=your_tmdb_api_key
```

*(Note: Depending on your specific configuration, you might also need Cloudinary and Nodemailer credentials if utilized in the respective routes.)*

### Running the Application

**Start the Backend Server:**
```bash
cd server
npm run server
```
The server will run on `http://localhost:3000` (or your configured `PORT`).

**Start the Frontend Development Server:**
```bash
cd client
npm run dev
```
The Vite development server will start, typically on `http://localhost:5173`. Open this URL in your browser to view the application.

## Project Structure

```
QuickShow-Modified/
├── client/                 # React frontend application
│   ├── public/             # Static assets
│   ├── src/                # React components, pages, and context
│   ├── package.json        # Frontend dependencies
│   └── vite.config.js      # Vite configuration
└── server/                 # Node.js backend application
    ├── configs/            # Database and other configurations
    ├── controllers/        # Route controllers (logic)
    ├── middleware/         # Custom Express middlewares (auth, etc.)
    ├── models/             # Mongoose database schemas
    ├── routes/             # Express API routes
    ├── package.json        # Backend dependencies
    └── server.js           # Express server entry point
```

## License
ISC
