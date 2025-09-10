# SB Medusa - E-commerce Platform

A complete e-commerce solution built with Medusa.js backend and Next.js frontend for Sardar Bikes.

## 🚀 Project Structure

This repository contains two main applications:

- **`sardarbikes/`** - Medusa.js backend API
- **`sardarbikes-storefront/`** - Next.js frontend store

## 🛠️ Tech Stack

### Backend (Medusa.js)

- **Framework**: Medusa.js v2.10.1
- **Database**: PostgreSQL with MikroORM
- **Language**: TypeScript
- **Runtime**: Node.js >=20

### Frontend (Next.js)

- **Framework**: Next.js 15.3.1
- **UI Library**: @medusajs/ui, @headlessui/react
- **Styling**: Tailwind CSS
- **Language**: TypeScript
- **React**: 19.0.0-rc

## 📋 Prerequisites

- Node.js >=20
- PostgreSQL database
- npm or yarn package manager

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/sb-medusa.git
cd sb-medusa
```

### 2. Backend Setup (Medusa.js)

```bash
cd sardarbikes

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your database credentials

# Run database migrations
npm run build
npm run seed

# Start the development server
npm run dev
```

The backend will be available at `http://localhost:9000`

### 3. Frontend Setup (Next.js)

```bash
cd sardarbikes-storefront

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your Medusa backend URL

# Start the development server
npm run dev
```

The frontend will be available at `http://localhost:8000`

## 🔧 Environment Variables

### Backend (.env)

```env
DATABASE_URL=postgres://username:password@localhost:5432/sardarbikes
JWT_SECRET=your-jwt-secret
COOKIE_SECRET=your-cookie-secret
```

### Frontend (.env.local)

```env
NEXT_PUBLIC_MEDUSA_BACKEND_URL=http://localhost:9000
NEXT_PUBLIC_BASE_URL=http://localhost:8000
```

## 📁 Project Features

### Backend Features

- ✅ Product management
- ✅ Order processing
- ✅ Customer management
- ✅ Payment integration
- ✅ Inventory tracking
- ✅ Admin dashboard
- ✅ API endpoints
- ✅ Database seeding

### Frontend Features

- ✅ Product catalog
- ✅ Shopping cart
- ✅ Checkout process
- ✅ User authentication
- ✅ Order management
- ✅ Responsive design
- ✅ SEO optimized

## 🧪 Testing

### Backend Tests

```bash
cd sardarbikes
npm run test:unit
npm run test:integration:http
npm run test:integration:modules
```

### Frontend Tests

```bash
cd sardarbikes-storefront
npm run lint
```

## 🚀 Deployment

### Backend Deployment

1. Build the application: `npm run build`
2. Start the production server: `npm start`
3. Ensure PostgreSQL database is accessible
4. Set up environment variables in production

### Frontend Deployment

1. Build the application: `npm run build`
2. Start the production server: `npm start`
3. Configure environment variables for production

## 📝 Available Scripts

### Backend Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run seed` - Seed database with sample data
- `npm run test:unit` - Run unit tests
- `npm run test:integration:http` - Run HTTP integration tests
- `npm run test:integration:modules` - Run module integration tests

### Frontend Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you have any questions or need help, please:

- Open an issue on GitHub
- Check the [Medusa.js documentation](https://docs.medusajs.com/)
- Check the [Next.js documentation](https://nextjs.org/docs)

## 🙏 Acknowledgments

- [Medusa.js](https://medusajs.com/) for the amazing e-commerce framework
- [Next.js](https://nextjs.org/) for the React framework
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework
