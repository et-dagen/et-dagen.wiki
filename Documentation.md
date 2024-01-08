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





# API
The etdagen.no API enables the visitor, as well as the website administrators to access information about events, companies and more. Administrators will also have the ability of modifying user data, event details and company descriptions.



## /api/code
The `/api/code` API endpoint has the purpose of handling unique codes that connects new users to a registered company upon registration. In the registration form, visitors are able to register their user as a company user, instead of the default user type. This requires the unique code that must be supplied by a website administrator. When a correct company code is entered, the API automatically associates the user with it's company.

The endpoints for creating and deleting codes are only available to system administrators.



## /api/company

- `GET /api/company` returns all companies from the database. If the query parameter `companyUID` is set it will return only the specified company.
- `POST /api/company` is only accessible by administrators and creates a new company in the database. It accepts a body of the format:
```ts
{
   description?: string
   logo?: string
   name: string
   type: 'partner' | 'sponsor' | 'mainPartner'
   webpage: string
}
```
- `PUT /api/company` updates a specified company in the database. The endpoint is accessible by administrators and company administrators (that is a user with type _company_ and with _companyUID_ set to the company that is to be modified). The endpoint accepts the same body as `POST /api/company` with one addition; the `companyUID` key specifies which company to modify.
- `DELETE /api/company` is only accessible by administrators and deletes a company from the database. The `companyUID` key of the request body specified which company to delete.


## /api/event

- `POST /api/event` creates a new event in the database. Admins and company users are the only ones who can create new events (company can only create events for their own company). The request body has the format
```ts
{
  limitedCapacity: bool
  capacity: number // null if limitedCapacity is false
  companyUID: string
  date: {
    end: string // ISO 8601
    start: string // ISO 8601
  },
  description: string
  location: {
    map: string // URL to Mazemap or Google Maps
    name: string // Place name or address
  },
  title: string
  eventType: string // 'presentation' | 'dinner' | 'other'
}
```

- `DELETE /api/event` deletes an existing event in the database. Admins can delete any event, and company users can delete their own events. The body has format 
```ts
{
  eventUID: string
  companyUID: string // companyUID of the event, not the user
}
```

- `PUT /api/event` overwrites an existing event, and is used for updating the information of a given event. The endpoint uses the same rules as the POST request endpoint, except the body also contains the eventUID (which is a string). Since the PUT request completely overwrites an event, any data that is _null_ or _undefined_ will be removed in the database; to prevent this, there will be thrown an error if there is any undefined data.

## /api/user


## /api/job

- `GET /api/job` fetches jobs from the database. Add `jobUID` as a query param to specify a job, otherwise all jobs will be fetched.
- `POST /api/job` creates a new job in the database. Only admins and company admins (companyUID matches that of the user) can create new jobs. The endpoint takes a body of the format
```ts
{
  companyUID: string
  title: string
  description: string
  deadline: string // iso 8601
}
```
- `PUT /api/job` modifies a job in the db. The same restrictions as the POST endpoint apply. The body accepts the same keys as the POST request, but you only need to include those that you wish to update. Setting a key value to _null_ will return an error. In addition the body accepts an extra key `jobUID` which is the job to be modified.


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
  limitedCapacity: bool
  capacity: number, // null if limitedCapacity is false
  companyUID: string,
  date: {
    end: string, // ISO 8601
    start: string // ISO 8601
  },
  description: string,
  location: {
    map: string, // URL to Mazemap or Google Maps
    name: string // Place name or address
  },
  title: string,
  eventType: string // 'presentation' | 'dinner' | 'other'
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





# Guidelines



## Development



### Issues

Issues should be created for all new features and bugs. The issue should be assigned to the person who will be working on it. The issue should be labeled with the appropriate label(s).

When deciding to work on a new issue, assign yourself to the issue and move it to the `In progress` column on the project board.

When opening a branch for the issue, click the `Create a branch` under `Development` on the GitHub issue page. Name the branch `feature/issue_number-issue-title-in-kebab-case`, and select `Checkout locally`. For example, if the issue number is 42 and the issue title is `Add a new page`, the branch should be named `feature/42-add-a-new-page`.

When the issue is completed, create a pull request and assign the pull request to the person who should review it. The issue should be moved to the `In review` column on the project board.

When the pull request is approved, merge it into the `main` branch and close the issue.




### Branches

_NB! All branches created working on issues should be branched off of `dev`._

The project uses the following branch naming conventions:

- `main` - The main branch. This branch is protected and requires a pull request to be merged.
- `feature/issue_number-issue-title-in-kebab-case` - A branch for a new feature.
- `fix/...` - A branch for a bug fix.
- `refactor/...` - A branch for refactoring.
- `chore/...` - A branch for miscellaneous tasks.
- _More may be added in the future._




### Commits

- See [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/#summary) conventions for commit messages.

- The projects has been configured with a [husky pre-commit](https://github.com/typicode/husky) hook that runs `npm run lintfix` before every commit. This ensures that the code style is consistent.




### Pull requests

- Pull requests should be created for all new features and bugs. The pull request should be assigned to the person who should review it. The pull request should be labeled with the appropriate label(s).



## Wiki Documentation
To maintain consistency and ease of understanding, we follow the following documentation standards:

1. Use Markdown: Write documentation using Markdown syntax for easy readability and portability.
2. Use headings: Structure your documentation using headings and subheadings.
3. Provide examples: Include code snippets and examples to demonstrate the usage of different features.
4. Add diagrams and images: Use visual aids to clarify complex concepts or workflows.
5. Update regularly: Keep the documentation up to date as the project evolves.