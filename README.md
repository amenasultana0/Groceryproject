# GroceryTrack - Smart Inventory Management System

GroceryTrack is a comprehensive web-based inventory management system designed specifically for food businesses, grocery stores, restaurants, and farms. It helps businesses track inventory, manage expiry dates, prevent waste, and make data-driven decisions to improve profitability.

## 🌟 Features

### Core Functionality
- **Inventory Management**: Track products with real-time stock levels, expiry dates, and quantities
- **Expiry Date Tracking**: Automated monitoring and alerts for expiring and expired items
- **Barcode Scanning**: Quick item entry using barcode scanner integration
- **Voice Commands**: Add items using voice recognition
- **Multi-Category Support**: Organize products by categories (fruits, vegetables, dairy, etc.)
- **Shopping List**: Generate and manage shopping lists based on inventory needs

### Analytics & Reporting
- **Business Analytics**: Track waste patterns, sales trends, and inventory turnover
- **Revenue Forecasting**: Predict future revenue based on historical data
- **Waste Prevention Metrics**: Monitor and optimize to reduce food waste
- **Sales Reports**: Comprehensive sales tracking by category, product, and time period
- **Expense Tracking**: Monitor business expenses and cost analysis
- **Custom Reports**: Generate detailed reports with customizable date ranges

### AI-Powered Features
- **Smart Suggestions**: AI-powered recipe suggestions based on available ingredients (Gemini API)
- **Automated Insights**: Business intelligence and optimization recommendations
- **Predictive Analytics**: Forecast demand and optimize ordering cycles

### User Management
- **Authentication**: Secure login/signup with JWT tokens
- **OAuth Integration**: Login with Google and GitHub
- **Multi-Factor Authentication (MFA)**: Enhanced security with 2FA
- **Role-Based Access**: Team management with different permission levels
- **User Profiles**: Personalized dashboards and preferences

### Notifications & Alerts
- **Real-Time Notifications**: Socket.io-based live updates
- **Expiry Alerts**: Notifications for items expiring soon or expired
- **Low Stock Warnings**: Automated alerts when inventory runs low
- **Custom Alert Settings**: Configurable notification preferences

### Additional Features
- **Seasonal Produce Guide**: What's in season by state and month
- **Multi-Location Support**: Manage inventory across multiple locations
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Dark/Light Theme**: Customizable UI preferences
- **Internationalization**: Multi-language support
- **Privacy & Security**: GDPR-compliant data handling

## 🛠 Technology Stack

### Backend
- **Node.js** with **Express.js** - Server framework
- **MongoDB** with **Mongoose** - Database and ODM
- **Socket.io** - Real-time WebSocket communication
- **JWT** (jsonwebtoken) - Authentication
- **Passport.js** - OAuth authentication (Google, GitHub)
- **bcrypt** - Password hashing
- **node-cron** - Scheduled tasks for notifications
- **axios** - HTTP client for external APIs

### Frontend
- **HTML5, CSS3, JavaScript** - Core web technologies
- **Font Awesome** - Icon library
- **Chart.js** (implied) - Data visualization
- **HTML5-QRCode** (implied) - Barcode scanning

### External APIs
- **Gemini API** - AI-powered suggestions and insights
- **OpenFoodFacts API** (implied) - Product information from barcodes

## 📁 Project Structure

```
Groceryproject/
├── config/
│   └── passport.js              # Passport OAuth configuration
├── cron/                         # Cron job configurations
├── data/
│   └── seasonalItems.json       # Seasonal produce data by state/month
├── middleware/
│   ├── authMiddleware.js        # JWT authentication middleware
│   └── errorHandler.js          # Global error handling
├── models/
│   ├── Category.js              # Category schema
│   ├── DailySales.js            # Daily sales tracking
│   ├── Expense.js               # Expense records
│   ├── Notification.js          # Notification schema
│   ├── Product.js               # Product/inventory schema
│   ├── Sales.js                 # Sales transactions
│   ├── ShoppingList.js          # Shopping list items
│   ├── Suggestion.js            # AI suggestions log
│   ├── Supplier.js              # Supplier information
│   └── User.js                  # User accounts
├── routes/
│   ├── authRoutes.js            # Authentication endpoints
│   ├── categoryRoutes.js        # Category management
│   ├── expenseRoutes.js         # Expense tracking
│   ├── mfaRoutes.js             # Multi-factor authentication
│   ├── notifications.js         # Notification endpoints
│   ├── productRoutes.js         # Inventory/product management
│   ├── reportRoutes.js          # Analytics and reports
│   ├── salesRoutes.js           # Sales tracking
│   ├── settingsRoutes.js        # User settings
│   ├── shoppingList.js          # Shopping list management
│   ├── suggestionRoutes.js      # AI suggestions (Gemini)
│   ├── userRoutes.js            # User management
│   └── [other routes]           # Additional functionality
├── public/
│   ├── index.html               # Landing page
│   ├── dashboard.html           # Main dashboard
│   ├── dashboard.js             # Dashboard functionality
│   ├── dashboard.css            # Dashboard styling
│   ├── login.html               # Login page
│   ├── signup.html              # Registration page
│   ├── inventory.html           # Inventory management
│   ├── reports.html             # Reports and analytics
│   ├── reports.js               # Report generation logic
│   ├── suggestions.html         # AI suggestions interface
│   ├── suggestions.js           # Suggestions functionality
│   ├── categories.html          # Category management
│   ├── expiring-soon.html       # Expiring items view
│   ├── settings.html            # User settings
│   ├── list.html                # Shopping list
│   ├── personalization.html     # User preferences
│   ├── privacy.html             # Privacy policy
│   ├── terms.html               # Terms of service
│   ├── utils/
│   │   ├── authHelper.js        # Authentication utilities
│   │   └── categoryHelper.js    # Category utilities
│   └── [other files]            # Additional pages and assets
├── server.js                     # Main server entry point
├── expiryNotifier.js            # Expiry notification logic
├── package.json                 # Dependencies and scripts
└── .gitignore                   # Git ignore rules
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/amenasultana0/Groceryproject.git
   cd Groceryproject
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   # MongoDB
   MONGO_URI=your_mongodb_connection_string
   
   # Server
   PORT=3000
   
   # JWT Secret
   JWT_SECRET=your_jwt_secret_key
   
   # OAuth (Optional)
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   GITHUB_CLIENT_ID=your_github_client_id
   GITHUB_CLIENT_SECRET=your_github_client_secret
   
   # Gemini API (for AI suggestions)
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. **Start the server**
   
   Development mode (with auto-restart):
   ```bash
   npm run dev
   ```
   
   Production mode:
   ```bash
   npm start
   ```

5. **Access the application**
   
   Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## 📡 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/google` - OAuth Google login
- `GET /api/auth/github` - OAuth GitHub login

### Products/Inventory
- `GET /api/products` - Get all products
- `POST /api/products` - Add new product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product
- `GET /api/products/low-stock` - Get low stock items
- `GET /api/products/expiring-soon` - Get expiring items
- `GET /api/products/stock-levels` - Get stock level summary

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create category
- `PUT /api/categories/:id` - Update category
- `DELETE /api/categories/:id` - Delete category

### Reports
- `GET /api/reports/sales-trend` - Get sales trends
- `GET /api/reports/sales-by-category` - Sales breakdown by category
- `GET /api/reports/top-products` - Top performing products
- `GET /api/reports/wastage/by-category` - Waste by category
- `GET /api/reports/wastage/value` - Waste value analysis
- `GET /api/reports/stock-turnover` - Inventory turnover rate

### Notifications
- `GET /api/notifications` - Get all notifications
- `GET /api/notifications/unread-count` - Get unread count
- `PUT /api/notifications/mark-read` - Mark notifications as read
- `DELETE /api/notifications/:id` - Delete notification

### Shopping List
- `GET /api/shopping-list` - Get shopping list items
- `POST /api/shopping-list` - Add item to shopping list
- `PUT /api/shopping-list/:id` - Update shopping list item
- `DELETE /api/shopping-list/:id` - Remove item from shopping list

### AI Suggestions
- `POST /api/gemini-suggestions` - Get AI-powered suggestions

### Sales & Expenses
- `GET /api/sales` - Get sales records
- `POST /api/sales` - Add sales record
- `GET /api/expenses` - Get expenses
- `POST /api/expenses` - Add expense

### Settings
- `GET /api/settings` - Get user settings
- `PUT /api/settings` - Update settings

### Seasonal Produce
- `GET /api/produce?state=STATE&month=MONTH` - Get seasonal produce by location

## 🎯 Usage

### For Restaurants
1. Add your ingredients and track expiry dates
2. Set up alerts for expiring items to reduce waste
3. Generate shopping lists based on low stock
4. Get recipe suggestions based on available ingredients
5. Track food costs and analyze waste patterns

### For Grocery Stores
1. Manage inventory across multiple categories
2. Scan barcodes for quick product entry
3. Monitor stock levels and automate reordering
4. Track sales trends and top-selling products
5. Optimize pricing and reduce expired inventory

### For Farms
1. Track produce freshness and harvest dates
2. Use seasonal produce guides for planning
3. Monitor storage conditions and inventory
4. Manage sales and distribution
5. Track expenses and revenue

## 🔐 Security Features
- JWT-based authentication
- Password hashing with bcrypt
- Multi-factor authentication support
- OAuth integration (Google, GitHub)
- Session management
- CORS protection
- Rate limiting (express-rate-limit)
- Secure HTTP headers

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📄 License
This project is licensed under the ISC License.

## 👨‍💻 Author
**Amena Sultana**
- GitHub: [@amenasultana0](https://github.com/amenasultana0)

## 🙏 Acknowledgments
- OpenFoodFacts API for product information
- Google Gemini API for AI-powered suggestions
- Socket.io for real-time functionality
- MongoDB for robust data storage

---

**Note**: This is a comprehensive inventory management system designed to help food businesses reduce waste, optimize operations, and make data-driven decisions. For support or questions, please open an issue on GitHub.
