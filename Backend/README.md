# Medical Center Management System - Backend

A comprehensive backend API for managing medical center operations including patient management, appointments, prescriptions, billing, and inventory management.

## Architecture

This backend follows a modular MVC (Model-View-Controller) architecture with the following structure:

- **Controllers**: Handle HTTP requests and business logic
- **Models**: Database operations and data access layer
- **Routes**: API endpoint definitions
- **Middlewares**: Authentication and request processing
- **Config**: Database and external service configurations
- **Lib**: Utility functions and helpers

## Technologies Used

### Core Technologies
- **Node.js** - Runtime environment
- **Express.js** - Web application framework
- **MySQL** - Primary relational database
- **Firebase Firestore** - NoSQL database for real-time features
- **Firebase Admin SDK** - Server-side Firebase operations

### Key Dependencies
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT authentication
- **nodemailer** - Email service
- **puppeteer** - PDF generation
- **qrcode** - QR code generation
- **pdfkit** - PDF document creation
- **mysql2** - MySQL database driver
- **sequelize** - ORM for database operations
- **cors** - Cross-origin resource sharing
- **dotenv** - Environment variable management

## Project Structure

```
Backend/
├── config/
│   ├── db.js                 # MySQL database configuration
│   ├── firebase.js           # Firebase Admin SDK setup
│   └── firebase-admin.json   # Firebase service account key
├── controllers/
│   ├── authController.js     # Authentication logic
│   ├── patientController.js  # Patient management
│   ├── appointmentController.js # Appointment handling
│   ├── prescriptionController.js # Prescription management
│   ├── billingController.js  # Billing operations
│   ├── inventoryController.js # Medicine inventory
│   ├── assistantController.js # Assistant management
│   ├── dashboardController.js # Dashboard statistics
│   ├── emailController.js    # Email services
│   └── reportController.js   # Report generation
├── models/
│   ├── authModel.js          # User authentication models
│   ├── patientModel.js       # Patient data models
│   ├── appointmentModel.js   # Appointment data models
│   ├── prescriptionModel.js  # Prescription data models
│   ├── billingModel.js       # Billing data models
│   ├── inventoryModel.js     # Inventory data models
│   ├── assistantModel.js     # Assistant data models
│   ├── dashboardModels.js    # Dashboard statistics models
│   ├── emailModel.js         # Email data models
│   └── reportModel.js        # Report data models
├── routes/
│   ├── authRoutes.js         # Authentication endpoints
│   ├── patientRoutes.js      # Patient management endpoints
│   ├── appointmentRoute.js   # Appointment endpoints
│   ├── prescriptionRoutes.js # Prescription endpoints
│   ├── billingRoutes.js      # Billing endpoints
│   ├── inventoryRoutes.js    # Inventory endpoints
│   ├── assistantRoutes.js    # Assistant management endpoints
│   ├── dashboardRoutes.js    # Dashboard endpoints
│   ├── emailRoutes.js        # Email service endpoints
│   ├── reportRoute.js        # Report generation endpoints
│   ├── patientAuthRoutes.js  # Patient authentication
│   └── temporyPatientRoutes.js # Temporary patient handling
├── middlewares/
│   └── authMiddleware.js     # Authentication middleware
├── lib/
│   └── pdfGenerator.js       # PDF generation utilities
├── package.json              # Dependencies and scripts
└── server.js                 # Main application entry point
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MySQL Database
- Firebase Project with Admin SDK

### Environment Variables
Create a `.env` file in the Backend directory with the following variables:

```env
# Database Configuration
DB_HOST=localhost
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=medical_center_db
DB_PORT=3307

# Server Configuration
PORT=3000

# JWT Configuration
JWT_SECRET=your_jwt_secret_key

# Email Configuration (Nodemailer)
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password

# Firebase Configuration
# (Firebase config is handled via firebase-admin.json file)
```

### Installation Steps

1. **Clone the repository and navigate to Backend directory**
   ```bash
   cd Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Database Setup**
   - Create a MySQL database named `medical_center_db`
   - Import the required database schema (SQL file should be provided)
   - Update database credentials in `.env` file

4. **Firebase Setup**
   - Create a Firebase project
   - Generate a service account key
   - Save the key as `config/firebase-admin.json`
   - Enable Firestore in your Firebase project

5. **Start the server**
   ```bash
   npm start
   ```

The server will run on `http://localhost:3000` (or the port specified in your .env file).

## API Documentation

### Authentication Endpoints

#### Doctor Registration
- **POST** `/api/auth/register/step1` - Store basic doctor information
- **POST** `/api/auth/register/step2` - Complete doctor registration with credentials

#### Login Endpoints
- **POST** `/api/auth/doctor-login` - Doctor authentication
- **POST** `/api/auth/assistant-login` - Assistant authentication

#### Assistant Management
- **POST** `/api/auth/register-assistant` - Register new assistant
- **POST** `/api/auth/change-assistant-password` - Change assistant password

#### Patient Registration
- **POST** `/api/auth/register-patient` - Register new patient

### Patient Management
- **GET** `/api/patients/` - Fetch all patients
- **PUT** `/api/patients/:id` - Update patient information
- **GET** `/api/patients/:id` - Get specific patient details

### Appointment Management
- **POST** `/api/appointments/add` - Create new appointment
- **GET** `/api/appointments/` - Fetch all appointments
- **POST** `/api/appointments/admit` - Admit patient for consultation
- **POST** `/api/appointments/remove` - Remove patient from queue

### Prescription Management
- **POST** `/api/prescriptions/add` - Create new prescription
- **GET** `/api/prescriptions/pending` - Get pending prescriptions
- **GET** `/api/prescriptions/patient/:patientId` - Get patient prescriptions

### Inventory Management
- **GET** `/api/inventory/` - Fetch all inventory items
- **POST** `/api/inventory/add` - Add new medicine to inventory
- **PUT** `/api/inventory/:id` - Update inventory item
- **DELETE** `/api/inventory/:id` - Remove inventory item

### Billing Operations
- **POST** `/api/billing/create` - Create new bill
- **GET** `/api/billing/prescription/:id` - Get prescription billing details
- **POST** `/api/billing/save-payment` - Save payment information

### Dashboard Statistics
- **GET** `/api/dashboard/stats` - Get dashboard statistics and analytics

### Email Services
- **GET** `/api/emails/patient/:patientId` - Get patient email
- **POST** `/api/emails/send-prescription` - Send prescription via email

### Reports
- **POST** `/api/reports/revenue` - Generate revenue and profit reports

## Database Schema

The system uses both MySQL and Firebase Firestore:

### MySQL Tables
- **doctors** - Doctor information and credentials
- **patients** - Patient personal and medical information
- **assistants** - Assistant accounts and permissions
- **appointments** - Appointment scheduling and status
- **prescriptions** - Medical prescriptions and diagnosis
- **medicine_inventory** - Medicine stock and pricing
- **medicine_category** - Medicine categories and types
- **medicine_category_brand** - Medicine brands
- **payments** - Billing and payment records
- **inventory_billing** - Medicine billing details

### Firestore Collections
- **appointments** - Real-time appointment queue
- **prescriptions** - Real-time prescription updates
- **notifications** - System notifications

## Security Features

1. **Password Hashing**: Uses bcryptjs for secure password storage
2. **JWT Authentication**: Stateless authentication using JSON Web Tokens
3. **CORS Protection**: Configured CORS for frontend communication
4. **Input Validation**: Server-side validation for all inputs
5. **Environment Variables**: Sensitive data stored in environment variables

## 🌐 External Integrations

### Email Service (Nodemailer)
- Prescription delivery via email
- Automated notifications
- PDF attachments for prescriptions

### PDF Generation (Puppeteer & PDFKit)
- Prescription PDF generation
- Report generation
- QR code integration for prescriptions

### Firebase Services
- Real-time data synchronization
- Cloud storage for documents
- Push notifications

## API Response Format

All API responses follow a consistent format:

```json
{
  "success": true/false,
  "message": "Descriptive message",
  "data": {} // Response data when applicable,
  "error": "Error message when applicable"
}
```

## Error Handling

The API implements comprehensive error handling:

- **400 Bad Request** - Invalid input data
- **401 Unauthorized** - Authentication required
- **404 Not Found** - Resource not found
- **409 Conflict** - Duplicate entries
- **500 Internal Server Error** - Server errors

## Performance Features

1. **Connection Pooling**: MySQL connection pooling for optimal performance
2. **Async/Await**: Modern JavaScript async patterns
3. **Transaction Support**: Database transactions for data consistency
4. **Error Recovery**: Robust error handling and recovery mechanisms

## Development

### Running in Development Mode
```bash
npm run dev
```

### Testing
```bash
npm test
```

### Code Style
- Follow JavaScript ES6+ standards
- Use async/await for asynchronous operations
- Implement proper error handling
- Add comments for complex business logic

**Note**: This backend is designed to work seamlessly with the Next.js frontend application. Ensure both services are running for full functionality.
