# SynthLabel

**AI-Powered Image Generation + Decentralized Data Annotation Platform**

SynthLabel is a comprehensive platform that combines cutting-edge AI image generation with decentralized data annotation services. The platform consists of two main components: an AI image generation system for training custom models and generating high-quality images, and a decentralized data labeling marketplace powered by Solana blockchain.

## 🚀 Features

### 🎨 Image Generation Platform
- **Custom Model Training**: Train personalized AI models using your own image datasets
- **High-Quality Generation**: Generate stunning, high-resolution images with text prompts
- **Multiple Model Support**: Support for various AI model categories (Tech, Fashion, Food, etc.)
- **Fast Training Pipeline**: Optimized training process that completes in minutes
- **Style Customization**: Configure themes, focal points, moods, and color schemes
- **Batch Generation**: Generate multiple image variations from prompt packs

### 🏷️ Decentralized Data Annotation
- **Blockchain-Powered**: Solana-based payment system for transparent transactions
- **Crowdsourced Labeling**: Distributed workforce for data annotation tasks
- **Task Management**: Create and manage image labeling tasks with custom options
- **Worker Rewards**: Fair compensation system for data annotation workers
- **Quality Control**: Built-in validation and consensus mechanisms

## 🏗️ Architecture

SynthLabel is built as a modern, scalable monorepo with clear separation of concerns:

```
SynthLabel/
├── image-gen/                 # AI Image Generation Platform
│   ├── apps/
│   │   ├── backend/          # Express.js API server
│   │   ├── frontend/         # Next.js web application
│   │   └── docs/            # Documentation site
│   └── packages/
│       ├── db/              # Prisma database client
│       ├── common/          # Shared types and utilities
│       └── ui/              # Shared React components
└── decentralized-app/        # Data Annotation Platform
    ├── backend/             # Express.js API server
    ├── user-frontend/       # Next.js app for task creators
    └── worker-frontend/     # Next.js app for annotation workers
```

## 🛠️ Technology Stack

### Frontend
- **Framework**: Next.js 14 with React 19
- **Styling**: Tailwind CSS
- **State Management**: React Hooks
- **Wallet Integration**: Solana Wallet Adapter
- **HTTP Client**: Axios

### Backend
- **Runtime**: Bun (Image Gen) / Node.js (Data Annotation)
- **Framework**: Express.js
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT + Solana Wallet Signatures
- **File Storage**: AWS S3
- **AI Integration**: FalAI for image generation

### Blockchain
- **Network**: Solana
- **Payments**: Native SOL transactions
- **Wallet Support**: Multiple Solana wallets

### Infrastructure
- **Containerization**: Docker
- **Build System**: Turborepo
- **Database Hosting**: Neon (Serverless PostgreSQL)
- **Deployment**: Render, Vercel

## 📋 Prerequisites

- **Node.js** 18+ or **Bun** 1.2+
- **PostgreSQL** database
- **AWS S3** bucket for file storage
- **FalAI** API key for image generation
- **Solana RPC** endpoint

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/SynthLabel.git
cd SynthLabel
```

### 2. Install Dependencies

```bash
# For image generation platform
cd image-gen
bun install

# For decentralized annotation platform
cd ../decentralized-app
npm install
```

### 3. Environment Setup

#### Image Generation Platform
Create `.env` file in `image-gen/apps/backend/`:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/image_gen_db"
FAL_KEY="your_fal_ai_api_key"
S3_ACCESS_KEY="your_aws_access_key"
S3_SECRET_KEY="your_aws_secret_key"
ENDPOINT="your_s3_endpoint"
BUCKET_NAME="your_s3_bucket"
```

#### Data Annotation Platform
Create `.env` file in `decentralized-app/backend/`:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/annotation_db"
JWT_SECRET="your_jwt_secret"
RPC_URL="https://api.mainnet-beta.solana.com"
ACCESS_KEY_ID="your_aws_access_key"
ACCESS_SECRET="your_aws_secret_key"
```

### 4. Database Setup

```bash
# Image generation database
cd image-gen/packages/db
npx prisma migrate dev
npx prisma generate

# Data annotation database
cd ../../decentralized-app/backend
npx prisma migrate dev
npx prisma generate
```

### 5. Start Development Servers

#### Image Generation Platform
```bash
cd image-gen
bun run dev
```

#### Data Annotation Platform
```bash
# Backend
cd decentralized-app/backend
npm run dev

# User Frontend (Port 3001)
cd ../user-frontend
npm run dev

# Worker Frontend (Port 3002)
cd ../worker-frontend
npm run dev
```

## 📖 Usage

### Image Generation

1. **Train a Custom Model**:
   - Upload 10-30 high-quality images
   - Configure model parameters (category, theme, mood, etc.)
   - Wait for training completion (typically 5-10 minutes)

2. **Generate Images**:
   - Select a trained model
   - Enter descriptive prompts
   - Choose number of variations
   - Download generated images

### Data Annotation

1. **Create Annotation Tasks** (Task Creators):
   - Connect Solana wallet
   - Upload images for annotation
   - Pay 0.1 SOL per task
   - Monitor annotation progress

2. **Complete Annotation Tasks** (Workers):
   - Connect Solana wallet
   - Browse available tasks
   - Submit annotations
   - Earn SOL rewards

## 🔧 API Documentation

### Image Generation API

#### Train Model
```http
POST /ai/train
Content-Type: application/json

{
  "name": "My Custom Model",
  "category": "Tech",
  "theme": "Modern",
  "focalPoint": "Product",
  "mood": "Professional",
  "primaryColor": "#3B82F6",
  "zipUrl": "https://s3.amazonaws.com/bucket/model.zip"
}
```

#### Generate Images
```http
POST /ai/generate
Content-Type: application/json

{
  "modelId": "model-uuid",
  "prompt": "A futuristic tech product in modern style",
  "numImages": 4
}
```

### Data Annotation API

#### Create Task
```http
POST /v1/user/task
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "title": "Select the most clickable thumbnail",
  "options": [
    {"imageUrl": "https://example.com/image1.jpg"},
    {"imageUrl": "https://example.com/image2.jpg"}
  ],
  "signature": "solana_transaction_signature"
}
```

#### Submit Annotation
```http
POST /v1/worker/submission
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "taskId": "123",
  "selection": "456"
}
```

## 🐳 Docker Deployment

### Image Generation Platform
```bash
cd image-gen
docker-compose up -d
```

### Data Annotation Platform
```bash
cd decentralized-app
docker build -t synthlabel-backend -f docker/Dockerfile.backend .
docker build -t synthlabel-frontend -f docker/Dockerfile.frontend .
docker run -p 3000:3000 synthlabel-backend
docker run -p 3001:3000 synthlabel-frontend
```

## 🔒 Security Features

- **Wallet Authentication**: Cryptographic signature verification
- **JWT Tokens**: Secure API access control
- **Transaction Verification**: On-chain payment validation
- **Input Validation**: Comprehensive request sanitization
- **Rate Limiting**: API abuse prevention
- **CORS Protection**: Cross-origin request security

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [FalAI](https://fal.ai/) for AI model training and inference
- [Solana](https://solana.com/) for blockchain infrastructure
- [Prisma](https://prisma.io/) for database management
- [Next.js](https://nextjs.org/) for frontend framework
- [Turborepo](https://turbo.build/) for monorepo management

## 📞 Support

For support, please email: kunalbajaj20220@gmail.com

---