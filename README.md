# fyp
Simplified, comprehensive deployment checklist.
## 📋 Complete Simplified Deployment Guide## Step 1: Set Up MySQL on Aiven

   1. Sign up or log into Aiven.
   2. Click Create service and select MySQL.
   3. Choose the Free tier and select a cloud region close to you.
   4. Click Create service and wait for the status to change from Rebuilding to Running.
   5. Go to the Overview page and copy your Service URI (a long link starting with mysql://).

## Step 2: Prepare Your Node.js & EJS Code

   1. Open your terminal and install the required tools:
   
   npm install mysql2 dotenv
   
   2. Create or update your database connection file (e.g., db.js) to use environment variables:
   
   const mysql = require('mysql2');
   require('dotenv').config();
   // Connects using your secure internet linkconst connection = mysql.createConnection(process.env.DATABASE_URL);
   
   module.exports = connection;
   
   3. Open your package.json file and make sure you have this start command:
   
   "scripts": {
     "start": "node app.js"
   }
   
   
## Step 3: Push Your Project to GitHub

   1. Create a file named .gitignore in your app's main folder.
   2. Type these lines inside to protect your password files:
   
   node_modules/
   .env
   
   3. Commit your code and push it to your GitHub account.

## Step 4: Deploy Live on Render

   1. Log into Render.
   2. Click New + and choose Web Service.
   3. Pick your GitHub repository from the list.
   4. Fill out the configuration fields:
   * Runtime: Node
      * Build Command: npm install
      * Start Command: npm start
   5. Go to Environment Variables and click Add Environment Variable:
   * Key: DATABASE_URL
      * Value: (Paste the Service URI you copied from Aiven in Step 1)
   6. Click Create Web Service. Your app is now building and will be live in a few minutes!

------------------------------
