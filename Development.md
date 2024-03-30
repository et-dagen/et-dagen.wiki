- Development
  - Architecture
  - Routing
  - Data Fetching
  - Components

# Getting Started!
## Pre-requisites
- [Node.js](https://nodejs.org/en/) (v16.11.0 or higher)
- [pnpm](https://pnpm.io/) (v8.10.4 or higher)



## Installation
Clone the repository using SSH:
```bash
git clone
```

Install dependencies:

```bash
# Navigate to the project root
cd ./etdagen

# Install dependencies
pnpm install
```



## Setting up environments
Create a `.env` and `.env.development` file in the project root by copying the .env.example and file:

```bash
cp .env.example .env
cp .env.example .env.development
```

Replace `xxxxx` in the `.env*` file with the correct database value.

Add missing environment variables to the `.env*` file and Firebase admin SDK credentials, provided by the project manager.



## Running the development server
Start the development server on `http://localhost:3000`

```bash
pnpm dev
```



## Deployment
Automatic deployment to [Digital Ocean App Platform](https://docs.digitalocean.com/products/app-platform/) when merging into `main` branch. Admin control for website must be managed by Head of IT. However, the App Platform allows for minimal overhead for team.

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.