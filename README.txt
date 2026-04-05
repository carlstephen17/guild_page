DATABASE MySQL:

CREATE DATABASE guild_page;
use guild_page;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,  -- unique ID for each user
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    status VARCHAR(50) NOT NULL
);

Go to BACKEND folder and find .env file to input values

If ERROR (VITE NOT FOUND):
cd frontend
npm install
cd ..
npm run dev