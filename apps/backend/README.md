# Backend

A simple Node.js TypeScript backend project with Express.

## Features

- TypeScript support
- Express.js web framework
- CORS enabled
- Security headers with Helmet
- Health check endpoint
- Development mode with hot reload

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Development mode:
   ```bash
   npm run dev
   ```

3. Development mode with watch:
   ```bash
   npm run dev:watch
   ```

4. Build for production:
   ```bash
   npm run build
   ```

5. Start production server:
   ```bash
   npm start
   ```

## Available Scripts

- `npm run dev` - Start development server
- `npm run dev:watch` - Start development server with auto-reload
- `npm run build` - Build TypeScript to JavaScript
- `npm start` - Start production server
- `npm run clean` - Clean build directory

## API Endpoints

- `GET /` - Welcome message
- `GET /api/health` - Health check with server status

## Environment Variables

- `PORT` - Server port (default: 3001)
