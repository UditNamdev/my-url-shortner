# 🔗 URL Shortener

A full-stack URL Shortener application built using the **MERN stack** that converts long URLs into short, easy-to-share links.

The application provides a simple interface where users can enter a long URL and generate a unique shortened URL. When someone accesses the shortened URL, the backend identifies the original URL from the database and redirects the user to the destination.

---

## 🚀 Features

- 🔗 Convert long URLs into short URLs
- ⚡ Fast URL redirection
- 🆔 Generate unique short URL identifiers
- 💾 Store URLs using MongoDB
- 🌐 REST API based architecture
- 📱 Responsive frontend
- 🔄 Automatic redirection to original URLs
- 🛡️ Backend validation
- ☁️ Deployable frontend and backend architecture

---

## 🛠️ Tech Stack

### Frontend

- React.js
- Vite
- JavaScript
- CSS
- Axios

### Backend

- Node.js
- Express.js
- JavaScript
- MongoDB
- Mongoose

### Deployment

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas

---

# 🏗️ Architecture

```text
                  USER
                   │
                   ▼
            React Frontend
                   │
             HTTP Request
                   │
                   ▼
            Express Server
                   │
             API Routes
                   │
                   ▼
             Controller
                   │
                   ▼
              Mongoose
                   │
                   ▼
             MongoDB Atlas
                   │
                   ▼
              JSON Response
                   │
                   ▼
            React Frontend

For redirection:

User clicks short URL
        │
        ▼
Express Server
        │
        ▼
Short URL Route
        │
        ▼
Find short ID in MongoDB
        │
        ▼
Retrieve original URL
        │
        ▼
HTTP Redirect
        │
        ▼
Original Website
🔄 Complete Application Flow
1. User enters URL

The user enters a long URL into the React frontend.

For example:

https://www.example.com/products/category/electronics/mobile-phones

The frontend sends this URL to the backend through an HTTP request.

2. Frontend Request

The React application uses Axios to communicate with the backend.

React Component
      ↓
Axios
      ↓
POST /api/url/shorten

The long URL is sent inside the request body.

3. Express Route

The request reaches the Node.js/Express server.

Express matches the incoming request with the appropriate route.

POST /api/url/shorten

The route forwards the request to the corresponding controller.

4. Controller

The controller:

Receives the long URL.
Validates the input.
Generates a unique short identifier.
Creates the URL document.
Stores it in MongoDB.
Returns the shortened URL to the frontend.
5. MongoDB

MongoDB stores the mapping between the short identifier and the original URL.

Example:

{
    originalUrl: "https://www.example.com/products/...",
    shortCode: "a7X92k"
}

This mapping allows the server to find the original URL whenever someone uses the shortened URL.

6. Response to Frontend

After successfully storing the URL, the backend sends a JSON response.

MongoDB
   ↓
Controller
   ↓
Express Response
   ↓
Axios
   ↓
React

The frontend then displays the generated short URL to the user.

Example:

https://your-domain.com/a7X92k
🔀 URL Redirection Flow

When a user opens the shortened URL:

https://your-domain.com/a7X92k

the request reaches the backend.

The backend extracts:

a7X92k

from the URL.

It then queries MongoDB:

shortCode = "a7X92k"

If the corresponding document is found, the backend retrieves the original URL.

a7X92k
   ↓
MongoDB
   ↓
https://www.example.com/products/...

Finally, Express sends an HTTP redirect response.

User
 ↓
Short URL
 ↓
Express
 ↓
MongoDB
 ↓
Original URL
 ↓
Redirect
 ↓
Destination Website
🌐 REST APIs
Create Short URL
POST /api/url/shorten
Request
{
  "originalUrl": "https://www.example.com/very/long/url"
}
Response
{
  "shortUrl": "https://your-domain.com/a7X92k"
}
Redirect to Original URL
GET /:shortCode

Example:

GET /a7X92k

The backend finds the corresponding original URL and redirects the user.

🗄️ Database Design

The application uses MongoDB with Mongoose.

A URL document contains information such as:

URL
├── originalUrl
├── shortCode
└── createdAt

Conceptually:

{
    originalUrl: String,
    shortCode: String,
    createdAt: Date
}

The shortCode acts as the unique identifier for the shortened URL.

📂 Project Structure
URL-SHORTENER/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
⚙️ Environment Variables

Create a .env file inside the server directory.

PORT=5000
MONGO_URI=your_mongodb_connection_string

For the frontend, configure the backend URL according to your deployment.

Example:

VITE_API_URL=your_backend_url

Never commit .env files or database credentials to GitHub.

🛠️ Installation
1. Clone Repository
git clone https://github.com/UditNamdev/URL-SHORTENER.git
cd URL-SHORTENER
2. Install Backend Dependencies
cd server
npm install
3. Configure Environment Variables

Create:

server/.env

and add:

PORT=5000
MONGO_URI=your_mongodb_connection_string
4. Start Backend
npm run dev

The backend will start on:

http://localhost:5000
5. Install Frontend Dependencies

Open another terminal:

cd client
npm install
6. Start Frontend
npm run dev

Vite will provide the local frontend URL.

🧠 Key Challenges & Solutions
1. Generating Unique Short URLs
Challenge

Every long URL needs a unique short identifier so that different URLs don't point to the same destination.

Solution

Generate a unique short code and store it together with the original URL in MongoDB.

Long URL
   ↓
Generate Short Code
   ↓
Check uniqueness
   ↓
Store mapping
2. Fast Redirection
Challenge

Every shortened URL request requires a database lookup before redirecting the user.

Solution

The short code is used as the lookup key, allowing the backend to directly query the corresponding URL document.

For production, indexing the short-code field can further improve lookup performance.

3. Frontend-Backend Communication
Challenge

The frontend and backend are separate applications and may run on different ports or domains.

Solution

Axios is used for HTTP communication, while CORS is configured on the Express backend to allow requests from the frontend.

4. Deployment URL Configuration
Challenge

During development, the frontend communicates with localhost, but after deployment the backend has a different URL.

Solution

The API base URL is configured using environment variables so that development and production environments can use different backend URLs.

Development
Frontend → localhost backend

Production
Frontend → deployed backend
📈 Scalability

The application can be scaled for production by introducing:

1. Database Indexing

Create an index on shortCode so URL lookups remain efficient as the database grows.

shortCode → Indexed
2. Redis Caching

Frequently accessed short URLs can be cached in Redis.

Request
   ↓
Redis
   │
   ├── Cache Hit → Redirect
   │
   └── Cache Miss
          ↓
       MongoDB
          ↓
       Redis
          ↓
       Redirect

This reduces repeated database queries.

3. Horizontal Scaling

Multiple Node.js backend instances can run behind a load balancer.

                 Load Balancer
                 /     |      \
                /      |       \
          Server 1  Server 2  Server 3
                \      |       /
                 \     |      /
                   MongoDB

Because the backend is stateless, additional instances can handle incoming requests.

4. Rate Limiting

Rate limiting can prevent abuse and excessive URL-generation requests.

For example:

User
 ↓
Rate Limiter
 ↓
API
5. Analytics

The system can be extended to track:

Number of clicks
Last accessed time
Referrer
Device type
Browser
Geographic information

This would allow users to understand how their shortened links are being used.

🔒 Security

Important production security measures include:

Validate URLs before storing them
Use environment variables for secrets
Configure CORS properly
Add API rate limiting
Sanitize user input
Add request validation
Prevent abuse/spam
Use HTTPS in production
Add database indexes
Implement authentication for private URL management
🚀 Future Improvements
👤 User authentication
📊 URL analytics dashboard
📈 Click tracking
🗓️ URL expiration
🔗 Custom aliases
📱 QR code generation
📋 User URL history
🗑️ Delete URLs
🔐 Password-protected URLs
⚡ Redis caching
📊 Advanced analytics
🌍 Custom domains
🎯 Learning Outcomes

Through this project, I gained practical experience with:

MERN stack development
REST API design
Express.js routing
Controller-based backend architecture
MongoDB and Mongoose
React frontend development
Axios and HTTP communication
URL redirection
Environment variables
CORS
Frontend-backend integration
Deployment of full-stack applications
Basic production scalability concepts
👨‍💻 Author
Udit Namdev

B.Tech — Electrical Engineering
NIT Silchar

Interested in:

Software Development
Data Structures & Algorithms
Full-Stack Development
Backend Engineering
AI-powered Applications
