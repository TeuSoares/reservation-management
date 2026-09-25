# Reservation Management

## Project Screens

### 1 - Home

> Home page when loading the application

![Default Home](https://i.imgur.com/dDhoUdx.png)

### 2 - Authentication

> Check if the customer already has an account

![Login](https://i.imgur.com/DNNV4dC.png)

> Customer registration form

![User Registration](https://i.imgur.com/e3JJPao.png)

### 3 - Make a Reservation

> Email verification code

![Email Verification](https://i.imgur.com/TMvA4Od.png)

> Review the information and confirm the reservation

![Review and Confirm Reservation](https://i.imgur.com/VvnOwwf.png)

> Reservation confirmation email

![Reservation Confirmation Email](https://i.imgur.com/jh4aAzI.jpg)

## Technologies Used

### Front-end:

* Nuxt.js
* TypeScript
* Tailwind CSS
* Pinia for state management

### Back-end:

* PHP 8.2
* Laravel 11
* MySQL
* Docker
* Authentication with Laravel Sanctum
* Unit and integration tests with Pest

## Features

* [x] User verification and registration
* [x] Email notifications
* [x] Make a reservation
* [x] Edit user information

## How to Run

#### Prerequisites

* Node
* PHP 8.2
* Docker

#### First, clone this repository

```bash
    git clone https://github.com/TeuSoares/reservation-management.git
```

#### Setting up the server 👇

1. Start the server and enter the app container

```bash
    docker compose up -d nginx
    docker compose exec app bash
```

2. Install the dependencies

```bash
    composer install
```

3. Create the `.env` file and configure the required variables

```bash
    cp .env.example .env
```

```text
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```

```text
MAIL_MAILER=
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
```

4. Run the following commands: `php artisan key:generate` and `php artisan config:cache`

5. After creating your database and configuring it in the `.env` file, you can run the required database migrations. To do so, run:

`php artisan migrate`

#### Starting the front-end 👇

1. Access the web folder

```bash
    cd web
```

2. Install the dependencies

```bash
    npm install
```

3. Configure the `.env` file

```bash
    cp .env.example .env
```

```text
API_URL='http://localhost/api'
```

4. Start the project

```bash
    npm run dev
```

## Author

* **Mateus Soares** [LinkedIn](https://www.linkedin.com/in/mateus-soares-santos/)

## Version

1.0.0

## License

This project is licensed under the MIT License.
