# CI/CD Demo Project

This project demonstrates a Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions and Docker. The application is containerized and published to the GitHub Container Registry (GHCR).

## Project Structure

```
ci-cd-demo
├── .github
│   └── workflows
│       ├── ci.yml
│       ├── cd.yml
│       └── publish-ghcr.yml
├── src
│   ├── app
│   │   ├── main.py
│   │   └── __init__.py
│   └── tests
│       └── test_main.py
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── Makefile
└── README.md
```

## Getting Started

### Prerequisites

- Docker
- Docker Compose
- Python 3.x
- Git

### Setup

1. Clone the repository:
   ```
   git clone https://github.com/<your-github-username>/ci-cd-demo.git
   cd ci-cd-demo
   ```

2. Build the Docker image:
   ```
   docker build -t ci-cd-demo .
   ```

3. Run the application:
   ```
   docker-compose up
   ```

### Running Tests

To run the tests, execute the following command:
```
pytest src/tests
```

### CI/CD Workflows

- **Continuous Integration (CI)**: The `ci.yml` workflow runs tests and builds the application whenever code is pushed to the repository.
- **Continuous Deployment (CD)**: The `cd.yml` workflow deploys the application after a successful build.
- **Publish to GHCR**: The `publish-ghcr.yml` workflow publishes the Docker image to the GitHub Container Registry.

## License

This project is licensed under the MIT License. See the LICENSE file for details.