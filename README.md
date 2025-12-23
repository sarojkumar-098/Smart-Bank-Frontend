# SmartBank Frontend

A modern React-based frontend for the SmartBank banking system.

## Features

- **Dashboard**: Account summary, transaction trends, loan status
- **Account Management**: View and create bank accounts
- **Money Transfers**: Send money between accounts
- **Loan Management**: Apply for loans, view EMI schedules
- **Profile Management**: Update profile, complete KYC

## Tech Stack

- **Framework**: React 18 with TypeScript
- **State Management**: Redux Toolkit
- **UI Components**: Material-UI (MUI)
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Charts**: Recharts
- **Forms**: React Hook Form

## Quick Start

### Development

```bash
# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Start development server
npm start

# The app will be available at http://localhost:3000
```

### Production Build

```bash
# Create production build
npm run build

# Serve with a static server
npx serve -s build
```

### Using Docker

```bash
# Build the image
docker build -t smartbank-frontend .

# Run the container
docker run -p 80:80 smartbank-frontend
```

## Project Structure

```
smartbank-frontend/
├── public/              # Static files
├── src/
│   ├── components/      # Reusable components
│   │   ├── common/      # Layout, ProtectedRoute, etc.
│   │   └── ...
│   ├── pages/           # Page components
│   ├── services/        # API services
│   ├── store/           # Redux store and slices
│   ├── hooks/           # Custom hooks
│   ├── styles/          # Theme and global styles
│   ├── App.tsx          # Main app component
│   └── index.tsx        # Entry point
├── package.json
└── tsconfig.json
```

## Pages

- `/login` - User login
- `/register` - User registration
- `/dashboard` - Main dashboard with account overview
- `/accounts` - Account management
- `/transfers` - Money transfers
- `/loans` - Loan applications and management
- `/profile` - User profile and KYC

## Configuration

Create a `.env` file with:

```env
REACT_APP_API_URL=http://localhost:8000/api/v1
```

## Available Scripts

```bash
npm start    # Start development server
npm build    # Create production build
npm test     # Run tests
npm eject    # Eject from Create React App
```

## Connecting to Backend

Ensure the backend is running at the URL specified in `REACT_APP_API_URL`.

For local development:
1. Start the backend: `cd ../smartbank-backend && docker-compose up`
2. Start the frontend: `npm start`

## Features Overview

### Dashboard
- Total balance across all accounts
- Income/expense summary
- Transaction trends chart
- Active loans overview

### Accounts
- View all bank accounts
- Create new accounts (Savings, Current, Fixed Deposit)
- Check balance and daily limits

### Transfers
- Send money to other accounts
- View transaction history
- Real-time balance updates

### Loans
- Apply for Personal, Home, or Auto loans
- View EMI schedule
- Track repayment progress

### Profile
- Update personal information
- Complete KYC verification
- View account status

## Security

- JWT tokens stored in localStorage
- Automatic token refresh
- Protected routes with authentication check
- Role-based access control

## License

MIT
