# StreamingHub Backend API

A comprehensive Spring Boot backend for a video streaming platform with user authentication, movie management, subscriptions, and watchlist functionality.

## 🚀 Features

- **User Authentication & Authorization** (JWT-based)
- **Movie Management** (CRUD operations, search, categories)
- **Subscription Management** (Basic, Premium, Family plans)
- **Watchlist Functionality** (Add/remove movies, track progress)
- **Category Management** (Organize content by genres)
- **CORS Support** (Frontend integration ready)
- **H2 Database** (Development) / MySQL (Production ready)

## 🛠️ Technology Stack

- **Spring Boot 3.5.6**
- **Spring Security** (JWT Authentication)
- **Spring Data JPA**
- **H2 Database** (Development)
- **MySQL** (Production)
- **Lombok** (Code generation)
- **Maven** (Dependency management)

## 📋 Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- MySQL (for production)

## 🚀 Quick Start

### 1. Clone and Setup
```bash
cd streamhub
mvn clean install
```

### 2. Run the Application
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

### 3. Access H2 Console (Development)
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:streamhub`
- Username: `sa`
- Password: `password`

## 📚 API Documentation

### Authentication Endpoints

#### Sign Up
```http
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User
```http
GET /api/auth/me
Authorization: Bearer <jwt_token>
```

### Movie Endpoints

#### Get All Movies
```http
GET /api/movies
```

#### Get Movie by ID
```http
GET /api/movies/{id}
```

#### Search Movies
```http
GET /api/movies/search?q=action
```

#### Get Featured Movies
```http
GET /api/movies/featured
```

#### Get Movies by Category
```http
GET /api/movies/category/{categoryId}
```

#### Get Movies by Type
```http
GET /api/movies/type/MOVIE
GET /api/movies/type/SERIES
```

#### Get Top Rated Movies
```http
GET /api/movies/top-rated
```

#### Get Popular Movies
```http
GET /api/movies/popular
```

#### Watch Movie (Increment View Count)
```http
POST /api/movies/{id}/watch
```

### Category Endpoints

#### Get All Categories
```http
GET /api/categories
```

#### Get Category by ID
```http
GET /api/categories/{id}
```

#### Get Category by Name
```http
GET /api/categories/name/Action
```

### Subscription Endpoints (Authenticated)

#### Get My Subscriptions
```http
GET /api/subscriptions/my-subscriptions
Authorization: Bearer <jwt_token>
```

#### Get Active Subscription
```http
GET /api/subscriptions/active
Authorization: Bearer <jwt_token>
```

#### Create Subscription
```http
POST /api/subscriptions/subscribe?plan=BASIC
Authorization: Bearer <jwt_token>
```

Available plans: `BASIC`, `PREMIUM`, `FAMILY`

#### Cancel Subscription
```http
PUT /api/subscriptions/{subscriptionId}/cancel
Authorization: Bearer <jwt_token>
```

#### Renew Subscription
```http
PUT /api/subscriptions/{subscriptionId}/renew
Authorization: Bearer <jwt_token>
```

### Watchlist Endpoints (Authenticated)

#### Get My Watchlist
```http
GET /api/watchlist/my-watchlist
Authorization: Bearer <jwt_token>
```

#### Get Unwatched Movies
```http
GET /api/watchlist/unwatched
Authorization: Bearer <jwt_token>
```

#### Add to Watchlist
```http
POST /api/watchlist/add/{movieId}
Authorization: Bearer <jwt_token>
```

#### Remove from Watchlist
```http
DELETE /api/watchlist/remove/{movieId}
Authorization: Bearer <jwt_token>
```

#### Mark as Watched
```http
PUT /api/watchlist/mark-watched/{movieId}
Authorization: Bearer <jwt_token>
```

#### Update Watch Progress
```http
PUT /api/watchlist/progress/{movieId}?progress=75
Authorization: Bearer <jwt_token>
```

#### Get Watchlist Stats
```http
GET /api/watchlist/stats
Authorization: Bearer <jwt_token>
```

### Profile Endpoints (Authenticated)

#### Get Profile
```http
GET /api/profile
Authorization: Bearer <jwt_token>
```

#### Update Profile
```http
PUT /api/profile
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "Updated Name",
  "email": "updated@example.com"
}
```

#### Delete Profile
```http
DELETE /api/profile
Authorization: Bearer <jwt_token>
```

## 🔧 Configuration

### Database Configuration

#### H2 (Development - Default)
```properties
spring.datasource.url=jdbc:h2:mem:streamhub
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=password
```

#### MySQL (Production)
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/streamhub
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
```

### JWT Configuration
```properties
jwt.secret=mySecretKey
jwt.expiration=86400000
```

## 📊 Sample Data

The application comes with pre-loaded sample data including:
- 8 categories (Action, Comedy, Drama, etc.)
- 20+ movies and series
- Sample users (admin and regular user)
- Sample subscription

## 🔐 Security Features

- JWT-based authentication
- Password encryption (BCrypt)
- Role-based access control (USER, ADMIN)
- CORS configuration for frontend integration
- Protected endpoints for authenticated users

## 🎯 Frontend Integration

### CORS Configuration
The backend is configured to accept requests from:
- `http://localhost:3000` (React development)
- `http://127.0.0.1:3000`
- `file://` (Local HTML files)

### Authentication Flow
1. User signs up/logs in via `/api/auth/signup` or `/api/auth/login`
2. Backend returns JWT token
3. Frontend stores token and includes it in subsequent requests
4. Use `Authorization: Bearer <token>` header for protected endpoints

### Example Frontend Integration
```javascript
// Login
const login = async (email, password) => {
  const response = await fetch('http://localhost:8080/api/auth/login', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ email, password }),
  });
  const data = await response.json();
  localStorage.setItem('token', data.token);
  return data;
};

// Get movies (authenticated)
const getMovies = async () => {
  const token = localStorage.getItem('token');
  const response = await fetch('http://localhost:8080/api/movies', {
    headers: {
      'Authorization': `Bearer ${token}`,
    },
  });
  return response.json();
};
```

## 🚀 Deployment

### Production Configuration
1. Update `application.properties` for MySQL
2. Set proper JWT secret
3. Configure CORS for your domain
4. Build and deploy:
```bash
mvn clean package
java -jar target/streamhub-0.0.1-SNAPSHOT.war
```

## 📝 API Response Examples

### Successful Login Response
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "role": "USER",
    "createdAt": "2024-01-01T10:00:00",
    "isActive": true
  }
}
```

### Movie Response
```json
{
  "id": 1,
  "title": "Her",
  "description": "A lonely writer develops an unexpected relationship...",
  "imageUrl": "images/1.jpeg",
  "videoUrl": "videos/her.mp4",
  "releaseYear": 2013,
  "durationMinutes": 126,
  "type": "MOVIE",
  "status": "ACTIVE",
  "rating": 4.2,
  "viewCount": 1500,
  "isFeatured": true,
  "isPremium": false,
  "category": {
    "id": 1,
    "name": "Action",
    "description": "High-energy movies with thrilling sequences"
  }
}
```

## 🐛 Troubleshooting

### Common Issues

1. **CORS Errors**: Ensure your frontend URL is in the CORS configuration
2. **Authentication Errors**: Check JWT token validity and expiration
3. **Database Connection**: Verify database credentials and connection
4. **Port Conflicts**: Change server port in `application.properties` if needed

### Logs
Enable debug logging by setting:
```properties
logging.level.com.example.demo=DEBUG
```

## 📞 Support

For issues and questions, please check the logs and ensure all dependencies are properly configured.

---

**Happy Streaming! 🎬**
"# video_streaming_platform_backend" 
