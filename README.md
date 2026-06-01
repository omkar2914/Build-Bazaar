# BuildBazaar

A full-stack e-commerce platform for building custom PCs with AI chatbot assistance.

## Tech Stack

**Backend:** Node.js, Express.js, MongoDB, JWT  
**Frontend:** Next.js 14, TypeScript, Tailwind CSS, Shadcn/ui

## Features

- User authentication (JWT)
- Product catalog with search & filters
- Shopping cart & checkout
- PC configuration builder
- Order management & tracking
- AI-powered chatbot support

## Quick Start

### Prerequisites
- Node.js (v14+), MongoDB, npm

### Backend
```bash
cd backend
npm install
npm run dev  # runs on http://localhost:5000
```

`.env`:
```
MONGODB_URI=mongodb://localhost:27017/buildbazaar
JWT_SECRET=your_secret_key
PORT=5000
```

### Frontend
```bash
cd my-app
npm install
npm run dev  # runs on http://localhost:3000
```

`.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

## Key API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| GET | `/api/products` | List products |
| POST | `/api/cart/add` | Add to cart |
| POST | `/api/orders/create` | Place order |
| POST | `/api/ai-chat/message` | AI chat |

## License

ISC — [GitHub](https://github.com/omkarr-04/Build-Bazaar)
