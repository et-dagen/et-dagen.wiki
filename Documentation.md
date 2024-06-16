# API
The etdagen.no API enables the visitor, as well as the website administrators to access information about events, companies and more. Administrators will also have the ability of modifying user data, event details and company descriptions.



## Company User Registration
The `/api/code` API endpoint has the purpose of handling unique codes that connects new users to a registered company upon registration. In the registration form, visitors are able to register their user as a company user, instead of the default user type. This requires the unique code that must be supplied by a website administrator. When a correct company code is entered, the API automatically associates the user with it's company.

The endpoints for creating and deleting codes are only available to system administrators.

### `GET /api/code`
The `GET` endpoint is used for fetching all company registration codes registered in the database.
#### Usage
```ts
const { data: codes } = await useFetch('/api/code')
```

#### Response
```ts
{
  ...
  "firebaseEntryKey": {
    "code": "name-of-company-hash",
    "companyUID": "companyUID"
  },
  ...
}
```

### `POST /api/code`
The `POST` endpoint is made for creating registration codes for a given company by passing in the companyUID as a query parameter.
#### Usage
```ts
await $fetch('/api/code', {
  method: 'POST',
  query: {
    companyUID,
  },
})
```
or
```ts
await $fetch('/api/code/companyUID', { method: 'POST' })
```

#### Response
HTTPS Status: `201`

### Registration code validation
The `GET` code endpoint `/api/code/:code` is for validating a company registration code in order to proceed with company user registration.
#### Usage
When using this endpoint, we pass a code of type `string` as a query parameter to the endpoint.
```ts
const { data } = await useFetch(`/api/code/${registrationCode}`)
const { isValid } = data
```
or
```ts
const { isValid } = await $fetch(`/api/code/${registrationCode}`)
```
or
```ts
// Assuming the the variable is `code` instead of `registrationCode`
const { isValid } = await $fetch('/api/code', {
  query: {
    code,
  },
})
```

#### Response
The endpoint replies with a JSON object containing a single attribute `isValid` of type `boolean`.
```ts
interface Response {
  isValid: boolean;
}
```

```ts
{
  isValid: true,
}
```


## Companies `/api/company`
### `GET /api/company`
`GET /api/company` returns all companies from the database. If the query parameter `companyUID` is set it will return only the specified company.
#### Usage
```ts
const { data: companies } = await useFetch('/api/company') // renaming response data to `companies`
```

#### Response
```ts
interface Response {
  logo: string;
  name: string;
  type: 'main-partner' | 'partner' | 'sponsor';
  webpage: string;
}
```

```ts
{
  ...
  "firebaseEntryKey": {
    "logo": "https://storage.googleapis.com/firebase-project.appspot.com/companies/companyUID/image_name.png",
    "name": "Company Name",
    "type": "partner",
    "webpage": "https://www.website.com/"
  },
  ...
}
```

### `POST /api/company`
The `POST` endpoint is only accessible by administrators and creates a new company in the database.

#### Usage
The endpoint accepts a body of the format:
```ts
interface CompanyState {
   description?: string
   logo?: string
   name: string
   type: 'main-partner' | 'partner' | 'sponsor'
   webpage: string
}
```
```ts
let state: CompanyState;
...
// populate state attributes with values
...
await $fetch('/api/company', {
  method: 'POST',
  body: state,
})
```

#### Response
Upon successfully posting a new company to the firebase database, the endpoint replies with a JSON object with a lonely attribute `companyUID` holding the new firebase entry key corresponding to the company.
```ts
interface Response {
  companyUID: string;
}
```

```ts
{
  companyUID: 'firebaseEntryKey'
}
```

### `PUT /api/company`
The `PUT` endpoint updates a specified company in the database. The endpoint is accessible by administrators and company administrators (that is a user with type `company` and with `companyUID` set to the company that is to be modified). 

#### Usage
The endpoint accepts the same body as `POST /api/company` with one addition; the `companyUID` key specifies which company to modify.

#### Response
##### Happy Path
* **Company update successful:** HTTP Status `204`

##### Unhappy Paths
* **Insufficient user privileges:** HTTP Status `401`
* **Company not found:** HTTP Status `404`


### `DELETE /api/company`
The `DELETE` endpoint is only accessible by administrators and deletes a company from the database. The `companyUID` key of the request body specified which company to delete.

#### Usage
```ts
let uid: string;
...
await $fetch('/api/company', {
  method: 'DELETE',
  body: {
    companyUID: uid,
  },
})
```

#### Response
##### Happy Path
* **Deletion successful:** HTTP Status `204`

##### Unhappy Path
* **Insufficient user privileges:** HTTP Status `401`


### Fetching company events
The `GET` endpoint `/api/company/events/:companyUID` takes in the query parameter `companyUID`, and returns all events hosted by the respective company. The endpoint requires a minimum privilege level of `company`, meaning `basic` users do not have access to use the endpoint.

_**NB!** Using the endpoint as a_ `company` _user will only fetch events hosted by your company. However, _`admin` _users may receive all events across all companies._

#### Usage
```ts
const useAuth = useAuthStore()
const { data: events } = await useFetch('/api/company/events', {
  query: {
    companyUID: useAuth.user?.companyUID,
  },
})
```
or
```ts
const { data: events } = await useFetch(`/api/company/events/${useAuth.user?.companyUID}`)
```

#### Response
The endpoint will respond with a JSON object with entries of type `Event`.

```ts
type ProgrammeYear = 1 | 2 | 3 | 4 | 5;

interface Event {
  attendants: {
    [key: string]: string; // key: string, value: userUID
  }
  capacity: number | null;
  companyUID: string;
  date: {
    end: string; // ISO 8601
    start: string; // ISO 8601
  }
  description: string;
  location: {
    map: string;
    name: string;
  },
  registration: {
    end: string; // ISO 8601
    requirements: {
      programmes: string[];
      years: ProgrammeYear[];
    }
    start: string; // ISO 8601
  }
  title: string;
}
```

```ts
{
  ...
  "firebaseEntryKey": {
    "attendants": {
      ...
      "firebaseEntryKey": "firebaseUserUID"
      ...
    },
    "capacity": 100,
    "companyUID": "CompanyUID",
    "date": {
      "end": "1970-01-02T12:00",
      "start": "1970-01-01T12:00"
    },
    "description": "Event description.",
    "location": {
      "map": "https://www.linktomap.com",
      "name": "Location Name"
    },
    "registration": {
      "end": "1970-01-01T11:30",
      "requirements": {
        "programmes": [
          ...
          "Elektronisk systemdesign og innovasjon, Master 5 år",
          "Kybernetikk og robotikk, Master 5 år"
          ...
        ],
        "years": [
          2,
          3
        ]
      },
      "start": "1970-01-01T00:00"
    },
    "title": "Event Name"
  }
  ...
}
```


## Events `/api/event`

### `GET /api/event`
The `GET` endpoint `/api/event` allows a user to fetch information for a given `eventUID` which is passed to the endpoint as a query parameter. If no parameter is passed, the endpoint will return all events.

#### Usage
```ts
const { data: allEvents } = await useFetch('/api/event')
const { data: specificEvent } = await useFetch(`/api/event/${eventUID}`)
```
or
```ts
let eventUid: string;
...
const allEvents = await $fetch('/api/event')

const specificEvent = await $fetch('/api/event', {
  query: { eventUID: eventUid },
})
```

#### Response
The response of the endpoint will be equivalent of the response provided in the [Fetching company events](#fetching-company-events) section.

### `POST /api/event`
The `POST` endpoint `/api/event` creates a new event in the database. Admins and company users are the only ones who can create new events (company can only create events for their own company). The endpoint takes in a request body of type Event as disclosed in [Fetching company events](#fetching-company-events).

### `DELETE /api/event`
The `DELETE` endpoint `/api/event` deletes an existing event in the database. Admins can delete any event, and company users can delete their own events. Users with `company` privileges are only able to delete events hosted by their own company. Users with `admin` privileges however, may delete any event independent of host.
 
#### Usage
The endpoint takes on a request body with format:
```ts
interface Body {
  eventUID: string;
  companyUID: string;
}
```

```ts
let eventUid: string;
let userUid: string;
...
await $fetch('/api/event/register', {
  method: 'DELETE',
  body: {
    eventUID: eventUid,
    userUID,
  },
})
```

#### Response
##### Happy Path
* **Deletion successful:** HTTP Status `204`

##### Unhappy Path
* **Insufficient user privileges:** HTTP Status `401`
* **Cannot delete event hosted by another company:** HTTP Status `401`


### `PUT /api/event`
The `PUT` endpoint `/api/event` overwrites an existing event, and is used for updating the information of a given event. The endpoint uses the same rules as the POST request endpoint, except the body also contains the eventUID (which is a string). Since the PUT request completely overwrites an event, any data that is _null_ or _undefined_ will be removed in the database; to prevent this, there will be thrown an error if there is any undefined data.

## Users `/api/user`


## Jobs `/api/job`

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
  website: string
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

# Internationalisation

Our project utilised i18n for translation of content on the website. These languages, or locales, are located in the `locales/` directory. Here, files are named after their language code and country code (separated by hyphon). An example will be `en-US.json` for US English.

When using `i18n` in templates, we utilise the imported function `t()` where you pass in a string, which will map to the corresponding translation/language in your json file. An example is shown below.

## Example of usage of `t()` in template
```jsonc
// locales/en-US.json
index: {
  banner: {
    title: "Hello World!",
  }
}
```

```vue
<template>
  {{ $t('index.banner.title') }} // renders "Hello World!" for english locales.
</template>
```

**NB!** Note that when the string passed to the `t()` does not correspond to a route in the current language's json file, the output will be the literal string passed to the function.

In addition, it is wise to structure the json files in a logical manner. To some extent, this has been attempted by mimicing the hierarchy of the pages for the website. Therefore, the "main children" of the object will be the primary routes found directly in `pages/`, and the child is then further divided down into different subroutes and/or categories depending on the usage case.