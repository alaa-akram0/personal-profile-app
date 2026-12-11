# Personal Profile App

A simple personal profile web server built with Node.js and Express.js.

## Technologies Used

- Node.js
- Express.js
- JavaScript

## Features

- Displays a welcome message on the homepage.
- Provides a list of hobbies.
- Provides a list of technical skills.
- Exposes profile information through a JSON API.

## Installation

1. Clone the repository:

```bash
git clone https://github.com/alaa-akram0/personal-profile-app.git
```

2. Navigate to the project directory:

```bash
cd personal-profile-app
```

3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
node server.js
```

The server runs on port 3000.

## API Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Returns a welcome message |
| GET | `/hobbies` | Returns a list of hobbies |
| GET | `/skills` | Returns technical skills |
| GET | `/api/profile` | Returns profile information in JSON format |

## Example API Response

```json
{
  "name": "Camper Bot",
  "hobbies": ["cycling", "boating", "guitar"],
  "skills": ["JavaScript", "Node.js", "Express.js"]
}
```

## Author

Ala'a Akram

GitHub: [@alaa-akram0](https://github.com/alaa-akram0)