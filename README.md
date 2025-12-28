## Project overview


This project is a full-stack digital platform that collects, stores, and publishes market prices of basic goods such as food and household essentials. Authorized data collectors submit prices from different markets and locations, which are reviewed and approved by administrators before becoming publicly available. The system allows citizens, researchers, and decision-makers to view current prices, compare markets, and track price trends over time, helping improve price transparency, market monitoring, and informed economic decisions.




# High-Level Architecture

Frontend (Next.js App Router)
│
├── Server Actions / API Routes
│
├── Business Logic (services)
│
└── Database (PostgreSQL)




## How the System Works (Flow)
 
# Data Collection

Collector logs in

Selects:

Market

Product

Price

Unit (kg, liter, piece)

Submits price

Status = PENDING

# 2 Validation

Admin reviews submission

Approves or rejects

Approved prices become public

# 3 Public Access

Users can:

View prices by product

Compare markets

See price trends over time


src/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── register/
│   │
│   ├── dashboard/
│   │   ├── admin/
│   │   │   ├── users/
│   │   │   ├── products/
│   │   │   ├── markets/
│   │   │   └── approvals/
│   │   │
│   │   ├── collector/
│   │   │   └── submit-price/
│   │   │
│   │   └── analytics/
│   │
│   ├── prices/
│   │   ├── page.tsx       # public prices
│   │   └── [productId]/
│   │
│   ├── api/
│   │   ├── prices/
│   │   ├── products/
│   │   ├── markets/
│   │   └── auth/
│   │
│   └── page.tsx           # landing page
│
├── components/
│   ├── charts/
│   ├── tables/
│   ├── forms/
│   └── ui/
│
├── lib/
│   ├── prisma.ts
│   ├── auth.ts
│   └── permissions.ts
│
├── services/
│   ├── price.service.ts
│   ├── product.service.ts
│   └── market.service.ts
│
├── types/
│   └── index.ts
│
└── prisma/
    └── schema.prisma






# Core Tables Overview

User → Role
User → PriceSubmission
Market → PriceSubmission
Product → PriceSubmission


# Users Table

User
- id (UUID)
- name
- email
- password
- role (ADMIN | COLLECTOR | PUBLIC)
- createdAt

# Products Table

Product
- id
- name (Rice, Beans, Sugar)
- category (Food, Fuel, Hygiene)
- unit (kg, liter, piece)
- isActive

# Markets Table

Market
- id
- name (Kimironko Market)
- district
- sector
- latitude
- longitude

# Price Submissions Table (Core)

PriceSubmission
- id
- productId (FK)
- marketId (FK)
- submittedBy (FK → User)
- price
- currency (RWF)
- status (PENDING | APPROVED | REJECTED)
- submittedAt
- approvedAt


# Price History (Optional but Powerful)


PriceHistory
- id
- productId
- marketId
- price
- date






# Prisma Schema Example

model User {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  password  String
  role      Role
  prices    PriceSubmission[]
  createdAt DateTime @default(now())
}

model Product {
  id        String   @id @default(uuid())
  name      String
  category  String
  unit      String
  prices    PriceSubmission[]
}

model Market {
  id        String   @id @default(uuid())
  name      String
  district  String
  sector    String
  prices    PriceSubmission[]
}

model PriceSubmission {
  id          String   @id @default(uuid())
  price       Float
  currency    String
  status      Status
  product     Product @relation(fields: [productId], references: [id])
  productId   String
  market      Market  @relation(fields: [marketId], references: [id])
  marketId    String
  submittedBy User    @relation(fields: [userId], references: [id])
  userId      String
  submittedAt DateTime @default(now())
}

enum Role {
  ADMIN
  COLLECTOR
  PUBLIC
}

enum Status {
  PENDING
  APPROVED
  REJECTED
}





## Key Features to Implement (MVP)
* MVP (Phase 1) 

Authentication & roles

Submit price

Approve prices

Public price list

* Phase 2

Charts (price trends)

Market comparison

Export CSV

API for government use

* Phase 3

AI price anomaly detection

SMS alerts for price spikes

 