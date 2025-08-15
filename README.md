![Shoekart](client/src/Images/readmeImage.png)

It is a full-stack e-commerce application for selling shoes. It features a user-friendly interface for customers and a comprehensive admin panel for managing products, orders, and users.

## Features

### User Features

- User authentication (Sign up, Login, Reset Password)
- Browse products by category, brand, and price
- Search for products
- Add products to cart
- Checkout with Stripe
- View order history
- User profile management

### Admin Features

- Dashboard with sales and user statistics
- Product management (Add, Edit, Delete products)
- Order management
- User management
- Brand management
- Category management
- Coupon management

## Tech Stack

### Frontend

- React
- Vite
- React Router
- Axios
- Chart.js
- Tailwind CSS (based on `index.css` and component styling)

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT for authentication
- Stripe for payments
- Nodemailer for sending emails

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Node.js and npm installed
- MongoDB instance (local or cloud)

### Server Installation

1.  Navigate to the `server` directory:
    ```sh
    cd server
    ```
2.  Install NPM packages:
    ```sh
    npm install
    ```
3.  Create a `.env` file in the `server` directory and add the following environment variables:
    ```env
    PORT=5000
    MONGO_URI=<YOUR_MONGO_DB_URI>
    JWT_SECRET=<YOUR_JWT_SECRET>
    SMTP_EMAIL=<YOUR_EMAIL>
    SMTP_PASSWORD=<YOUR_EMAIL_PASSWORD>
    CLIENT_URL=http://localhost:5173
    STRIPE_SECRET_KEY=<YOUR_STRIPE_SECRET_KEY>
    STRIPE_WEBHOOK_SECRET=<YOUR_STRIPE_WEBHOOK_SECRET>
    ```
4.  Start the server:
    ```sh
    npm start
    ```
    or for development with nodemon:
    ```sh
    nodemon index.js
    ```

### Client Installation

1.  Navigate to the `client` directory:
    ```sh
    cd client
    ```
2.  Install NPM packages:
    ```sh
    npm install
    ```
3.  Start the client development server:
    ```sh
    npm run dev
    ```

The application should now be running on `http://localhost:5173`.

## Available Scripts

### Client

- `npm run dev`: Starts the development server.
- `npm run build`: Builds the application for production.
- `npm run lint`: Lints the source code.
- `npm run preview`: Previews the production build.

### Server

- `npm start`: Starts the server.
- `npm test`: Runs tests (currently not configured).
