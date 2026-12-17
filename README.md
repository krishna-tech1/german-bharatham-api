# German Bharatham Backend API

Modular REST API powering the **German Bharatham** community ecosystem across accommodation, jobs, food & groceries, local services, community posts, and user subscriptions.

**Live Deployment:** [https://german-bharatham-five.vercel.app](https://german-bharatham-five.vercel.app)

## Tech Stack

- Node.js & Express
- Prisma ORM (`prisma.config.ts`)
- PostgreSQL
- Vercel Node Serverless

## Project Structure

- `server.js` — Express entry point and route mounting
- `accommodationModule/`, `jobsModule/`, `foodGroceryModule/`, `servicesModule/`, `communityModule/`, `subscriptionModule/`, `userModule/`, `categoryModule/` — Domain feature modules
- `prisma/` — Database schema and migrations

## Getting Started

```bash
git clone https://github.com/krishna-tech1/german-bharatham-api.git
cd german-bharatham-api && npm install
npx prisma generate && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
