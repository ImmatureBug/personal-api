# Personal API - HNG DevOps Stage 1

This is my Stage 1 submission for the HNG DevOps track. I built a small API with Node.js and Express, then deployed it on an AWS EC2 server with Nginx sitting in front of it.

## Running it locally

```bash
git clone https://github.com/ImmatureBug/personal-api.git
cd personal-api
npm install
node index.js
```

The API will be available at http://localhost:3000

## Endpoints

### GET /
```json
{ "message": "API is running" }
```

### GET /health
```json
{ "message": "healthy" }
```

### GET /me
```json
{
  "name": "Oluwadarasimi Olowe",
  "email": "oloweoluwadarasimi@gmail.com",
  "github": "https://github.com/ImmatureBug"
}
```

## Live URL
http://54.226.60.86

## How I deployed it
1. I look up an Ubuntu server on AWS EC2.
2. I configured the Nginx to forward traffic to the app.
3. I actually used PM2 to keep the app running in the background.
