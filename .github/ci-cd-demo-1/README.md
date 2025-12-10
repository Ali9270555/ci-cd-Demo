# CI/CD Demo Project

This project demonstrates a Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions and Docker. The application is structured to facilitate easy development and deployment.

## Project Structure

```
ci-cd-demo
├── src
│   ├── index.js            # Entry point of the application
│   ├── controllers         # Contains business logic for different routes
│   │   └── index.js
│   └── utils              # Utility functions for various tasks
│       └── index.js
├── .github
│   └── workflows
│       ├── ci.yml         # CI pipeline for testing and building the application
│       └── publish-ghcr.yml # Workflow for publishing Docker image to GHCR
├── Dockerfile              # Instructions for building the Docker image
├── .dockerignore           # Files to ignore when building the Docker image
├── package.json            # npm configuration file
├── .env.example            # Example of environment variables
└── README.md               # Project documentation
```

## Getting Started

### Prerequisites

- Node.js and npm installed
- Docker installed
- GitHub account

### Installation

1. Clone the repository:
   ```
   git clone https://github.com/<your-github-username>/ci-cd-demo.git
   cd ci-cd-demo
   ```

2. Install dependencies:
   ```
   npm install
   ```

### Running the Application

To run the application locally, use the following command:
```
node src/index.js
```

### CI/CD Pipeline

This project includes a CI/CD pipeline defined in the `.github/workflows` directory. The `ci.yml` file runs tests and builds the application on every push, while the `publish-ghcr.yml` file publishes the Docker image to GitHub Container Registry.

### Docker

To build the Docker image, run:
```
docker build -t <your-github-username>/ci-cd-demo:latest .
```

To run the Docker container, use:
```
docker run -p 3000:3000 <your-github-username>/ci-cd-demo:latest
```

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.