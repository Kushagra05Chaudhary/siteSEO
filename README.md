# RideX Vehicle Rentals

Ride Smart, Ride Free

## About

RideX is a modern vehicle rental service platform featuring a sleek, responsive design with smooth animations and interactive elements.

## Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla)
- Web3Forms for contact form submissions

## Deployment

This project is configured for deployment on **Vercel**.

### Prerequisites

- Git repository initialized
- Vercel account (vercel.com)
- Node.js (for local development)

### Deploy to Vercel

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-github-repo>
   git push -u origin main
   ```

2. **Deploy via Vercel Dashboard**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **Deploy via Vercel CLI** (optional)
   ```bash
   npm install -g vercel
   vercel
   ```

### Environment Variables

If you need to use the Web3Forms contact form, add your API key:
- Update the `access_key` in `script.js` or use environment variables

## Project Structure

```
ridexSEO/
├── ridex.html          # Main landing page
├── script.js           # JavaScript functionality
├── images/             # Image assets
├── package.json        # Project metadata
├── vercel.json         # Vercel configuration
├── .gitignore          # Git ignore rules
└── .vercelignore       # Vercel ignore rules
```

## Local Development

Simply open `ridex.html` in your browser, or use a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server
```

## Features

- Responsive design for all devices
- Smooth scrolling navigation
- FAQ accordion system
- Contact form integration
- Modern animations and transitions

---

**Deployed on Vercel** 🚀
