# Database Setup Guide

The application requires a **PostgreSQL** database to run. You have two main options for setting this up: using a free cloud database like Supabase, or running it locally using Docker. 

Once you have your database running, you will need to add the connection string to a `.env` file in the root of the project.

---

## Option 1: Supabase (Cloud - Easiest)

Supabase offers a generous free tier and provisions a PostgreSQL database for you in seconds. You don't need to install anything on your machine.

1. **Sign Up / Log In**: Go to [Supabase.com](https://supabase.com/) and sign in with your GitHub account or email.
2. **Create a Project**: Click "New Project", give it a name, and generate a strong database password (Make sure to save this password).
3. **Get the Connection String**: 
   - Once the database is provisioned, click the **Connect** button at the top of the project dashboard.
    Supabase supports **Direct**, **Session Pooler**, and **Transaction Pooler** connection strings from this **Connect** flow.
   - Select/Copy **Direct** connection string option.
	   - It will look something like this: `postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT-REF].supabase.co:5432/postgres`
1. **Update `.env`**:
	- Create or edit your `.env` file and replace `[YOUR-PASSWORD]` with the password you created in step 2.
	   ```env
	   DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT-REF].supabase.co:5432/postgres"
	   SESSION_SECRET="super-secret-local-dev-key"
	   ```

---

## Option 2: Docker Desktop (Local)

If you prefer to run the database completely locally and already have [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed, you can spin up a Postgres container in one command.

1. **Start the Database**: Open your terminal (PowerShell) and run the following command:


```bash
docker run --name <project-name>-pg -e POSTGRES_PASSWORD=mysecretpassword -e POSTGRES_DB=<project-name> -p 5432:5432 -d postgres
```
#### Example
   ```bash
   docker run --name finvault-pg -e POSTGRES_PASSWORD=mysecretpassword -e POSTGRES_DB=finvault -p 5432:5432 -d postgres
   ```
2. **Update `.env`**: Create or edit your `.env` file in the root of your project:
   ```env
   DATABASE_URL="postgresql://postgres:mysecretpassword@localhost:5432/finvault"
   SESSION_SECRET="super-secret-local-dev-key"
   ```

---

## Initializing the Database

Regardless of which option you chose, once your `.env` file is set up with the correct `DATABASE_URL`, you need to apply the schema and seed the database with initial users.

1. **Push the Schema**: This creates the necessary tables in your database.
   ```bash
   npm run db:push
   ```

2. **Seed the Database**: This populates the database with some dummy accounts and data (Optional but recommended).
   ```bash
   npx tsx --env-file=.env server/seed.ts
   ```

You are now ready to start the application! Run `npm run dev` to start the server.

