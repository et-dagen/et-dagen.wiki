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
Create a `.env` and a `firebase-admin.key.json` file in the project root by copying the .env.example and firebase-admin.key.json.example files:

```bash
cp .env.example .env
cp firebase-admin.key.json.example firebase-admin.key.json
```

Replace `xxxxx` in the `.env` file with the correct database value.

Add missing environment variables to the `.env` file and Firebase admin SDK credentials, provided by the project manager.



## Running the development server
Start the development server on `http://localhost:3000`

```bash
pnpm dev
```



## Deployment
_**COMMING SOON!** Automatic deployment to Digital Ocean app when merging into `main` branch._

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.


# API
The etdagen.no API enables the visitor, as well as the website administrators to access information about events, companies and more. Administrators will also have the ability of modifying user data, event details and company descriptions.

## /api/code
The `/api/code` API endpoint has the purpose of handling unique codes that connects new users to a registered company upon registration. In the registration form, visitors are able to register their user as a company user, instead of the default user type. This requires the unique code that must be supplied by a website administrator. When a correct company code is entered, the API automatically associates the user with it's company.

The endpoints for creating and deleting codes are only available to system administrators.

## /api/company
The `/api/company` endpoint serves the purpose of handling administration of companies. In addition, the universally available `GET` method, allows a visitor to fetch all companies who either is a partner or sponsor of E&T-dagene.

All methods with the exception of `GET` is restricted to system administrators.

## /api/event

## /api/user

# Models
## Database
### Company
```ts
{
  logo: string,
  name: string,
  type: 'main-partner' | 'partner' | 'sponsor',
  website: string,
}
```

### Event
```ts
{
  attendants: {
    key: string // UserUID
  },
  capacity: string, // 'null' for unlimited capacity
  companyUID: string,
  date: {
    end: string, // ISO 8601
    start: string // ISO 8601
  },
  description: string,
  location: {
    map: string, // URL to Mazemap or Google Maps
    name: string
  },
  title: string
}
```

### Registration Code
```ts
{
  code: string,
  companyUID: string
}
```

### Study Programme
```ts
{
  name: string,
  type: 'integrated' | 'master' | 'bachelor',
}
```

### User
```ts
{
  currentYear: number, // Ranging 1 to 5
  studyProgram: string,
  updated: number, // UNIX timestamp
  userType: undefined | 'company' | 'admin'
}
```

# Writing Documentation
## Wiki Documentation Standards
To maintain consistency and ease of understanding, we follow the following documentation standards:

1. Use Markdown: Write documentation using Markdown syntax for easy readability and portability.
2. Use headings: Structure your documentation using headings and subheadings.
3. Provide examples: Include code snippets and examples to demonstrate the usage of different features.
4. Add diagrams and images: Use visual aids to clarify complex concepts or workflows.
5. Update regularly: Keep the documentation up to date as the project evolves.