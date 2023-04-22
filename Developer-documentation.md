# Getting started

## Architecture

The project is split in two different parts: the frontend, which sits in the `app` folder and the API, which is located in the `server` folder.

## Package manager

This project is currently using `pnpm` as a package manager. Be sure to use it too, to ensure proper module resolution. Documentation can be found at [https://pnpm.io/](https://pnpm.io/).

## Requirements

You need Docker to develop on this project easily.

## Getting started with code

First, run the database in the background using Docker.

```bash
docker compose up -d db
```

Then launch the development API server.

```bash
pnpm nodemon src/index.ts
```