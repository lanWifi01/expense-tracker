# Project Setup

## Backend Initialization

The backend is initialized using npm.

### Dependencies

| Package | Type | Purpose |
|---|---|---|
| express | dependency | Backend web framework |
| nodemon | devDependency | Automatically restarts the server during development |

### Installation

```bash
cd server
npm init -y
npm install express
npm install -D nodemon
```

### Development Scripts

- `npm run dev` - Starts the backend using Nodemon.
- `npm start` - Starts the backend using Node.js.

### Laravel Comparison

| Laravel | Express / Node.js |
|---|---|
| composer.json | package.json |
| composer require | npm install |
| require-dev | devDependencies |
| php artisan serve | nodemon |

### Key Learning

Express simplifies HTTP server development in Node.js.

Nodemon automatically restarts the server when source files change.

## Node.js Module System

This project uses ES Modules (ESM).

The `"type": "module"` property in package.json
allows us to use `import` and `export`.

Example:

```javascript
import express from 'express';
```

### CommonJS vs ES Modules

| CommonJS | ES Modules |
|---|---|
| require() | import |
| module.exports | export |
| Older Node.js module system | Modern JavaScript module system |
