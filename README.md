## 🚀 Part 1: Running the Web Application (Laravel + React)

Please follow the below instructions to run this branch in your machine:

1. Clone this repository

    ```bash
    git clone https://github.com/sabuj0012i/laravel-react-messanger.git
    ```
2. Navigate to the cloned project directory

    ```bash
    cd laravel-react-messanger
    ```

3. Install PHP dependencies

    ```bash
    composer install
    ```

4. Install Node.js dependencies

    ```bash
    npm install
    ```

5. Environment setup

    ```bash
    # Copy environment file
    cp .env.example .env

    # Generate application key
    php artisan key:generate
    ```

6. **Configure your `.env` file**

    ```php
    APP_NAME="laravel-react-messanger"
    APP_URL=http://localhost:8000

    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=laravel-react-messanger
    DB_USERNAME=your_username
    DB_PASSWORD=your_password
    ```

7. **Database setup**

    ```bash
    # Create database (make sure MySQL/PostgreSQL is running)
    # Then run migrations
    php artisan migrate

    # If you have seeders to populate dummy data (optional)
    php artisan db:seed
    ```

8. Start the development server

    ```bash
    composer run dev
    ```

9. Access the application

    ```bash
    Open your browser and visit: `http://localhost:8000`
    ```
