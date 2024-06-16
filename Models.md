# Models
## Company
```ts
{
  logo: string,
  name: string,
  type: 'main-partner' | 'partner' | 'sponsor',
  website: string
}
```



## Registration Code
```ts
{
  code: string,
  companyUID: string
}
```

## Study Programme
```ts
{
  name: string,
  type: 'integrated' | 'master' | 'bachelor',
}
```



## User
```ts
{
  currentYear: number, // Ranging 1 to 5
  studyProgram: string,
  updated: number, // UNIX timestamp
  userType: undefined | 'company' | 'admin'
}
```