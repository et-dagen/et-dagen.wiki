# Welcome to the MTELSYS Carrier Fair Website

## Overview
This website is designed for the carrier fair organized by the electronics students at MTELSYS, NTNU, Trondheim. It provides information about the fair, participating companies, and allows students to interact with the event.

## Technologies Used
The website is built using the following technologies:

- NUXT 3 with Composition API: A powerful framework for building modern web applications with Vue.js.
- Husky Pre-Commits with ESLint and Prettier: Ensures code quality and consistent formatting.
- DigitalOcean: The project is hosted on DigitalOcean.com, providing scalability and reliability.

## Additional Technology Suggestions
Here are some additional technologies you can consider adding to your tech stack:

- Axios: A promise-based HTTP client for making API requests.
- Tailwind CSS: A utility-first CSS framework for rapid UI development.
- Jest and Vue Test Utils: Testing frameworks for unit and component testing.
- Storybook: A tool for developing UI components in isolation.
- Docker: Containerization platform for packaging and deploying applications.

## Beginner Guides
To help newcomers to web development get started, we have prepared the following beginner guides:

1. Git Guide:
   - [Git - The Simple Guide](https://rogerdudler.github.io/git-guide/) - A beginner-friendly guide that explains the basic concepts and commands of Git.
   - [Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials) - Comprehensive tutorials covering various Git topics, from basic to advanced usage.

2. Testing Guide with Jest and Vue Test Utils:
   - [Vue Testing Handbook](https://lmiller1990.github.io/vue-testing-handbook/) - A comprehensive guide to testing Vue components using Jest and Vue Test Utils.
   - [Testing Vue.js Components with Jest](https://www.sitepoint.com/testing-vue-components-jest/) - A tutorial that walks you through the process of testing Vue components using Jest.
3. Introduction to HTML, CSS, and JavaScript:
   - [MDN Web Docs: Learn HTML](https://developer.mozilla.org/en-US/docs/Learn/HTML)
   - [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
   - [JavaScript.info](https://javascript.info/)

4. NUXT.js Beginner's Guide:
   - [NUXT.js Documentation](https://nuxtjs.org/docs/get-started)
   - [NUXT.js Crash Course](https://www.youtube.com/watch?v=ltzlhAxJr74)

5. Deployment Guide using DigitalOcean:
   - [DigitalOcean Documentation](https://www.digitalocean.com/docs)
   - [Deploying a NUXT.js App to DigitalOcean](https://nuxtjs.org/docs/deployment/digitalocean-deployment)

# Development
  - Architecture
  - Routing
  - Data Fetching
  - Components

## Getting Started!
### Pre-requisites
- [Node.js](https://nodejs.org/en/) (v16.11.0 or higher)
- [pnpm](https://pnpm.io/) (v8.10.4 or higher)



### Installation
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



#### Setting up environments
Create a `.env` and `.env.development` file in the project root by copying the .env.example and file:

```bash
cp .env.example .env
cp .env.example .env.development
```

Replace `xxxxx` in the `.env*` file with the correct database value.

Add missing environment variables to the `.env*` file and Firebase admin SDK credentials, provided by the project manager.



### Running the development server
Start the development server on `http://localhost:3000`

```bash
pnpm dev
```



### Deployment
Automatic deployment to [Digital Ocean App Platform](https://docs.digitalocean.com/products/app-platform/) when merging into `main` branch. Admin control for website must be managed by Head of IT. However, the App Platform allows for minimal overhead for team.

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.