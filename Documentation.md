# Getting Started!
## Pre-requisites

## Installation

## Setting up environments

## Running the development server

## Deployment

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
