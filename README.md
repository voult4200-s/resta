# RestOS - Restaurant Management System

A comprehensive restaurant management system with POS terminal, kitchen display, billing, and analytics.

## Features

- **Multi-role Authentication**: Admin, Manager, Staff, and Kitchen Staff roles
- **POS Terminal**: Place orders with table management
- **Kitchen Display**: Real-time order tracking and status updates
- **Billing & Payments**: Process payments and generate receipts
- **Analytics Dashboard**: Revenue tracking and performance metrics
- **Dark/Light Mode**: Toggle between themes
- **Print & Download Bills**: Generate physical receipts and digital downloads
- **MongoDB Integration**: Persistent data storage

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or cloud service like MongoDB Atlas)

### Installation

1. **Clone or download the project**
   ```bash
   cd RestOS
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start MongoDB**
   - For local MongoDB: Make sure MongoDB is running on `mongodb://localhost:27017`
   - For MongoDB Atlas: Update the connection string in `server.js`

4. **Start the backend server**
   ```bash
   npm start
   ```
   The server will run on http://localhost:3001

5. **Open the application**
   - Open `index.html` in your browser
   - Or serve it through a local server for better experience

### Demo Accounts

- **Admin**: `admin` / `admin`
- **Manager**: `manager` / `manager`
- **Staff**: `staff` / `staff`
- **Kitchen**: `kitchen` / `kitchen`

## Features Overview

### Dark/Light Mode Toggle
- Click the toggle switch in the top navigation bar
- Theme preference is saved in localStorage

### Bill Print & Download
- View any bill from the Billing section
- Click "Print" to open a print-optimized version
- Click "Download" to save as a text file

### MongoDB Integration
- All data is now stored in MongoDB instead of localStorage
- Automatic data seeding on first run
- RESTful API endpoints for all operations

## API Endpoints

- `GET/POST /api/users` - User management
- `GET/POST/PUT /api/orders` - Order management
- `GET/POST/PUT /api/bills` - Billing management
- `GET/POST/PUT /api/menu` - Menu management
- `GET/POST/PUT /api/tables` - Table management
- `POST /api/auth/login` - User authentication
- `POST /api/auth/register` - User registration

## Technologies Used

- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Styling**: Custom CSS with CSS Variables for theming

## Development

To run in development mode with auto-restart:
```bash
npm install -g nodemon
npm run dev
```