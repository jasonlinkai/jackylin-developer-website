# JackyLin Developer Website

Multi-App Developer Portfolio Website

## Project Description

This is a multi-app developer website showcasing all applications developed by JackyLin. The website follows a portfolio-style architecture similar to GitHub profiles, where each app has its own dedicated section with privacy policy, terms of service, and support pages.

## Website Structure

### Main Pages

- **Home** (`index.html`)
  - Developer profile and information
  - List of all applications
  - Links to GitHub and LinkedIn

- **App Pages** (e.g., `word-king/index.html`)
  - Individual app details
  - App features and information
  - Links to legal documents

### App-Specific Pages

Each app has its own directory with:
- `index.html` - App homepage
- `privacy-policy.html` - Privacy policy
- `terms-of-service.html` - Terms of service
- `support.html` - Support and FAQ

## File Structure

```
.
├── index.html                  # Main homepage (portfolio)
├── styles.css                  # Shared stylesheet
├── app-ads.txt                 # Google AdMob verification (for Word King)
├── .well-known/
│   └── app-ads.txt            # Standard location ad verification
├── word-king/                  # Word King app
│   ├── index.html
│   ├── privacy-policy.html
│   ├── terms-of-service.html
│   └── support.html
├── vercel.json                 # Vercel deployment configuration
├── package.json                # Project configuration
└── README.md                   # This file
```

## Current Apps

### Word King
- **Description**: Professional English Vocabulary Learning App
- **Category**: Education
- **Platform**: iOS, Android
- **Version**: 1.6.2
- **Bundle ID**: com.app.wordking

## Adding New Apps

To add a new app:

1. Create a new directory for the app (e.g., `new-app/`)
2. Create the following files in that directory:
   - `index.html` - App homepage
   - `privacy-policy.html` - Privacy policy
   - `terms-of-service.html` - Terms of service
   - `support.html` - Support page
3. Update `index.html` to add the new app card in the apps grid
4. Use `../styles.css` for CSS in app subdirectories
5. Update navigation to link back to main homepage

## App Store Compliance

### iOS App Store Requirements

✅ **Privacy Policy** - Complete privacy policy page for each app  
✅ **Developer Website** - Application information and contact details  
✅ **Support Page** - User support and FAQ  
✅ **Terms of Service** - Clear terms and conditions  

### Google Play Store Requirements

✅ **Privacy Policy** - Compliant with Google Play policies  
✅ **Developer Information** - Developer contact information  
✅ **app-ads.txt** - Google AdMob advertising verification file (if applicable)  
✅ **Support Page** - User support and issue reporting channel  

## Deploy to Vercel

### Method 1: Using Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Run in project directory:
   ```bash
   vercel
   ```

3. Follow the prompts to complete deployment

### Method 2: Using GitHub Integration

1. Push this project to GitHub

2. In [Vercel Dashboard](https://vercel.com/dashboard):
   - Click "New Project"
   - Select your GitHub repository
   - Vercel will automatically detect settings and deploy

### Method 3: Using Vercel Dashboard

1. Login to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "New Project"
3. Upload project folder or connect Git repository
4. Vercel will automatically deploy

## Local Development

If you need to preview locally:

```bash
# Using serve
npx serve .

# Or using Python
python3 -m http.server 8000

# Or using Node.js http-server
npx http-server
```

Then open `http://localhost:8000` in your browser

## Features

- ✅ Multi-app portfolio architecture
- ✅ Responsive design, supports mobile and desktop devices
- ✅ English only
- ✅ Unified navigation system
- ✅ Modern UI design
- ✅ SEO optimized
- ✅ Security headers configured
- ✅ App store compliant

## Developer Information

- **Name**: JackyLin
- **Title**: Front-end Engineer
- **Location**: Taipei, Taiwan
- **GitHub**: [@jasonlinkai](https://github.com/jasonlinkai)
- **LinkedIn**: [jacky-lin-5175791a1](https://www.linkedin.com/in/jacky-lin-5175791a1)
- **Email**: loveguitar668@gmail.com

## License

© 2025 JackyLin. All rights reserved.
