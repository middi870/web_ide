    git clone <repository-url>
    cd web_ide
    ```

2.  **Install dependencies**
    ```bash
    # Install backend dependencies
    cd backend
    npm install

    # Install frontend dependencies
    cd ../frontend
    npm install
    ```

## Usage

### Development Mode

1.  **Start the backend server**
    ```bash
    cd backend
    npm start
    ```
    The server will start on `http://localhost:5000`.

2.  **Start the frontend development server**
    ```bash
    cd frontend
    npm start
    ```
    The application will open at `http://localhost:3000`.

### Using Docker

To run the application using Docker containers:

```bash
# Build and start the application
docker-compose up --build
```

To stop the application:

```bash
docker-compose down
```

## Project Structure

```
web_ide/
├── backend/          # Node.js backend
│   ├── src/
│   │   ├── index.js    # Server entry point
│   │   ├── routes/     # API routes
│   │   └── services/   # Business logic
│   └── package.json
├── frontend/         # React frontend
│   ├── src/
│   │   ├── components/ # UI components
│   │   ├── pages/      # Page components
│   │   ├── services/   # API services
│   │   └── App.js      # Main application component
│   └── package.json
├── docker-compose.yml  # Docker configuration
└── README.md
