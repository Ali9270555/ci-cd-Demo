# Makefile for CI/CD Demo Project

.PHONY: build test dockerize publish

build:
    python -m unittest discover -s src/tests

test:
    python -m unittest src/tests/test_main.py

dockerize:
    docker build -t ghcr.io/<your-github-username>/ci-cd-demo:latest .

publish: dockerize
    echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u <your-github-username> --password-stdin
    docker push ghcr.io/<your-github-username>/ci-cd-demo:latest