# Hospital Management System

A comprehensive web-based hospital management system built with Node.js, Express, MySQL, and Socket.IO. This system provides appointment scheduling, bed management, patient history tracking, and real-time updates for hospital administrators.

## Features

### 🏥 Core Functionality
- **Appointment Management**: Schedule and manage patient appointments with date/time validation
- **Bed Management**: Real-time bed allocation and tracking system
- **Patient History**: Complete patient records and treatment history
- **Emergency Queue**: Priority-based waiting system for emergency cases
- **Real-time Updates**: Live updates using Socket.IO for immediate notifications

### 🔐 Security & Authentication
- JWT-based authentication system
- Password hashing with bcrypt
- Rate limiting to prevent abuse
- CORS configuration for secure cross-origin requests
- Helmet.js for security headers

### 📊 Database Management
- MySQL database with comprehensive schema
- Automatic database initialization
- User management with admin privileges
- Data integrity and validation

## Tech Stack

### Backend
- **Node.js** (>=16.0.0)
- **Express.js** - Web framework
- **MySQL2** - Database driver
- **Sequelize** - ORM
- **Socket.IO** - Real-time communication
- **JWT** - Authentication
- **bcryptjs** - Password hashing

### Security & Middleware
- **Helmet.js** - Security headers
- **CORS** - Cross-origin resource sharing
- **Express Rate Limit** - API protection
- **Morgan** - Request logging

### Development Tools
- **Nodemon** - Development server with auto-reload
- **dotenv** - Environment variable management

## Installation

### Prerequisites
- Node.js (version 16 or higher)
- MySQL database server
- npm or yarn package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd hospital-management-system
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   NODE_ENV=development
   PORT=5000
   DB_HOST=localhost
   DB_USER=your_mysql_username
   DB_PASSWORD=your_mysql_password
   DB_NAME=hospital_db
   JWT_SECRET=your_jwt_secret_key
   ```

4. **Start the MySQL server** and ensure it's running

5. **Start the application**
   ```bash
   # Development mode (with auto-reload)
   npm run dev
   
   # Production mode
   npm start
   ```

6. **Access the application**
   - Backend API: http://localhost:5000
   - Frontend: http://localhost:5000 (served from public directory)

## Database Schema

The system uses the following main tables:

### Users Table
- User authentication and management
- Admin user created automatically with username: `admin`, password: `12345`

### Appointments Table
- Patient appointment scheduling
- Date and time validation to prevent conflicts
- Patient information storage

### Beds Table
- Bed allocation and status tracking
- Real-time availability monitoring
- Patient assignment management

### Waiting Queue Table
- Emergency patient prioritization
- Priority-based queue management
- Automatic displacement handling

### Patient History Table
- Complete treatment history
- Historical data for analysis
- Audit trail for compliance

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Appointments
- `GET /api/appointments` - Get all appointments
- `POST /api/appointments` - Create new appointment
- `PUT /api/appointments/:id` - Update appointment
- `DELETE /api/appointments/:id` - Delete appointment

### Beds
- `GET /api/beds` - Get all beds
- `PUT /api/beds/:number` - Update bed status
- `POST /api/beds/discharge` - Discharge patient

### History
- `GET /api/history` - Get patient history
- `POST /api/history` - Add history record

## Frontend Interface

The system includes a web-based frontend with the following features:

### Login Page (`/login.html`)
- Secure authentication
- Admin access with default credentials

### Main Dashboard (`/index.html`)
- Real-time bed status display
- Appointment management interface
- Patient history access
- Emergency queue monitoring

## Security Features

- **Password Security**: All passwords are hashed using bcrypt
- **JWT Authentication**: Secure token-based authentication
- **Rate Limiting**: Protection against brute force attacks
- **Input Validation**: Comprehensive data validation
- **CORS Protection**: Controlled cross-origin access
- **Security Headers**: Helmet.js for additional security

## Development

### Development Server
```bash
npm run dev
```
This starts the server with nodemon for automatic reloading during development.

### Production Build
```bash
npm start
```
This starts the production server.

### Environment Configuration
The application supports different environments:
- **Development**: Local development with relaxed CORS and detailed logging
- **Production**: Secure configuration with strict CORS and minimal logging

## Project Structure

```
hospital-management-system/
├── config/
│   ├── auth.config.js     # JWT configuration
│   └── database.js        # Database connection and setup
├── controllers/           # Business logic
│   ├── appointmentController.js
│   ├── authController.js
│   ├── bedController.js
│   └── historyController.js
├── middleware/            # Custom middleware
│   └── authJwt.js         # JWT authentication middleware
├── public/               # Frontend files
│   ├── index.html        # Main dashboard
│   ├── login.html        # Login page
│   ├── script.js         # Main JavaScript
│   ├── login.js          # Login functionality
│   ├── api.js            # API client
│   └── styles.css        # Styling
├── routes/               # API routes
│   ├── appointment.routes.js
│   ├── auth.routes.js
│   ├── bed.routes.js
│   └── history.routes.js
├── server.js             # Main server file
├── package.json          # Dependencies and scripts
├── .env                  # Environment variables (create this)
└── README.md            # This file
```

## Usage Examples

### Creating an Appointment
```javascript
// POST /api/appointments
{
  "patientId": "P001",
  "patientName": "John Doe",
  "age": 35,
  "gender": "Male",
  "appointmentDate": "2024-01-15",
  "appointmentTime": "10:00:00"
}
```

### Bed Allocation
```javascript
// PUT /api/beds/1
{
  "patientId": "P001",
  "patientName": "John Doe",
  "emergencyPriority": "High",
  "injuryType": "Fracture",
  "allotmentDate": "2024-01-15T10:00:00Z",
  "status": "Occupied"
}
```

## Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Check MySQL server is running
   - Verify database credentials in `.env`
   - Ensure database `hospital_db` exists

2. **Port Already in Use**
   - Change `PORT` in `.env` file
   - Check for other running instances

3. **Authentication Issues**
   - Verify JWT secret in `.env`
   - Check admin credentials (admin/12345)

### Logs
The application provides detailed logging:
- Development: Full request/response logging
- Production: Error and access logging only

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Check the issues section
- Review the documentation
- Contact the development team

---

**Note**: This is a development version. For production deployment, ensure proper security measures, database backups, and SSL configuration.