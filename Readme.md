# Personal Expense Tracker

A native Android application with Spring Boot backend for tracking daily spending with automated bank transaction imports.

## 🏗️ System Architecture

```
┌─────────────────┐    HTTPS/REST     ┌──────────────────────┐    JPA/Hibernate    ┌─────────────────┐
│   Android App   │ ◄──────────────── │  Spring Boot Backend │ ◄────────────────── │   PostgreSQL    │
│   (Java/Kotlin) │                   │    (Railway)         │                     │   (Railway)     │
└─────────────────┘                   └──────────────────────┘                     └─────────────────┘
        │                                        │
        │                                        │ Bank Integration
        │                                        ▼
        │                             ┌─────────────────┐
        │                             │   External APIs │
        │                             │                 │
        └─────────────────────────────┤   • Plaid API   │
          Manual Entry                │   • Other APIs  │
                                      └─────────────────┘
```

## 📱 Frontend (Android App)
- **Technology**: Native Android with Java/Kotlin
- **HTTP Client**: Retrofit for API communication
- **Local Storage**: Room database for caching
- **Features**:
  - Manual expense entry
  - Transaction categorization
  - Spending analytics and charts
  - Budget tracking and alerts
  - Settings and preferences

## 🚀 Backend (Spring Boot)
- **Hosting**: Railway (free tier)
- **Database**: PostgreSQL (Railway managed)
- **Authentication**: JWT tokens
- **Key Components**:
  - REST API endpoints
  - Spring Security configuration
  - Spring Data JPA for database operations
  - Scheduled jobs for bank sync
  - Transaction processing and categorization

### API Endpoints (Planned)
```
POST /api/auth/login              # User authentication
GET  /api/transactions            # Get user transactions
POST /api/transactions            # Create manual transaction
PUT  /api/transactions/{id}       # Update transaction
DELETE /api/transactions/{id}     # Delete transaction
GET  /api/categories              # Get expense categories
POST /api/categories              # Create custom category
GET  /api/accounts                # Get linked bank accounts
POST /api/accounts/link           # Link new bank account
GET  /api/analytics/spending      # Get spending analytics
GET  /api/budgets                 # Get budget information
```

## 🏦 External Integrations
- **Plaid API**: Primary bank connection service
  - Supports 12,000+ financial institutions
  - Real-time transaction data
  - Account balance information
  - Sandbox environment for development
- **Future integrations**: Credit cards, investment accounts

## 💾 Database Schema
```sql
-- Core tables
Users (id, email, password_hash, created_at)
Accounts (id, user_id, plaid_account_id, name, type, balance)
Categories (id, name, color, icon, user_id, is_default)
Transactions (id, account_id, amount, description, date, category_id, is_manual)
Budgets (id, user_id, category_id, amount, period, start_date)
```

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Mobile App** | Java/Kotlin + Android Studio | Native Android development |
| **Backend API** | Spring Boot + Maven | REST API and business logic |
| **Database** | PostgreSQL | Data persistence |
| **Hosting** | Railway | Backend and database hosting |
| **Authentication** | JWT | Secure API access |
| **HTTP Client** | Retrofit | Android HTTP requests |
| **Local Cache** | Room | Offline data storage |
| **Bank Integration** | Plaid SDK | Transaction imports |

## 📋 Development Roadmap

### Phase 1: Foundation 🏗️
- [x] Architecture planning
- [ ] Railway setup and PostgreSQL configuration
- [ ] Spring Boot project initialization
- [ ] Basic CRUD API endpoints
- [ ] API testing with Postman

### Phase 2: Core Functionality 📱
- [ ] Android project setup
- [ ] User authentication system
- [ ] Manual expense entry UI
- [ ] Transaction list and details
- [ ] Category management

### Phase 3: Bank Integration 🏦
- [ ] Plaid SDK integration
- [ ] Bank account linking flow
- [ ] Automated transaction import
- [ ] Transaction categorization logic
- [ ] Data synchronization

### Phase 4: Advanced Features 📊
- [ ] Spending analytics and charts
- [ ] Budget creation and tracking
- [ ] Notifications and alerts
- [ ] Export functionality
- [ ] UI/UX improvements

## 🚦 Getting Started

### Prerequisites
- Java 17+
- Android Studio
- Git
- Railway account (free)
- Plaid developer account

### Backend Setup
```bash
# Clone repository
git clone <repository-url>
cd expense-tracker-backend

# Configure Railway
railway login
railway init
railway add postgresql

# Set environment variables
# DATABASE_URL (automatically set by Railway)
# JWT_SECRET=your-secret-key
# PLAID_CLIENT_ID=your-plaid-client-id
# PLAID_SECRET=your-plaid-secret

# Deploy to Railway
railway up
```

### Android Setup
```bash
cd expense-tracker-android
# Open in Android Studio
# Update API_BASE_URL in constants
# Build and run
```

## 🔧 Configuration

### Railway Environment Variables
```
DATABASE_URL=postgresql://... (auto-generated)
JWT_SECRET=your-jwt-secret-key
PLAID_CLIENT_ID=your-plaid-client-id
PLAID_SECRET=your-plaid-secret-key
PLAID_ENVIRONMENT=sandbox # or production
```

### Android Configuration
```java
// Constants.java
public static final String API_BASE_URL = "https://your-app.railway.app/api/";
public static final String PLAID_PUBLIC_KEY = "your-plaid-public-key";
```

## 💰 Cost Estimation
- **Railway**: Free tier (500 hours/month)
- **Plaid**: 
  - Development: Free (Sandbox)
  - Production: ~$0.10-$0.30 per account/month
- **Total monthly cost**: $0 (development), $1-5 (production with few accounts)

## 🔒 Security Considerations
- JWT tokens for API authentication
- HTTPS encryption for all communications
- Plaid handles bank credentials (never stored locally)
- Input validation and sanitization
- Rate limiting on API endpoints

## 🤝 Contributing
This is a personal project, but suggestions and feedback are welcome!

## 📄 License
Personal use only

---
**Author**: [Your Name]  
**Started**: [Current Date]  
**Status**: Planning Phase
