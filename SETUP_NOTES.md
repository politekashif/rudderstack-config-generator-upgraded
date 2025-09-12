# RudderStack Config Generator - Setup Notes

## Overview
This repository contains the RudderStack Config Generator (Control Plane Lite), a self-hosted web application for configuring RudderStack data pipeline connections between sources and destinations.

## ⚠️ Important Notice
This application is **DEPRECATED** as noted in the original README. It's provided for educational and legacy purposes only.

## Setup Changes Made

### 1. Node.js Compatibility Fixes
- **Original Issue**: Application required Node.js v14 and failed on Node.js v24
- **Solution**: Modified `package.json` to allow Node.js v24+ compatibility

#### Changes Made:
```json
// Before
"engines": {
  "node": "<16"
}

// After  
"engines": {
  "node": ">=14"
}
```

### 2. Dependency Updates
- **Issue**: `node-sass` package incompatible with Node.js v24
- **Solution**: Replaced with modern `sass` package

#### Changes Made:
```json
// Before
"node-sass": "^4.13.1"

// After
"sass": "^1.32.0"
```

### 3. OpenSSL Compatibility
- **Issue**: Webpack build failing with OpenSSL errors on Node.js v24
- **Solution**: Added legacy OpenSSL provider flag

#### Changes Made:
```json
// Before
"start": "react-app-rewired start"

// After
"start": "NODE_OPTIONS=--openssl-legacy-provider react-app-rewired start"
```

## Running the Application

### Prerequisites
- Node.js v14+ (tested with v24.5.0)
- npm

### Installation
```bash
# Install frontend dependencies
npm install

# Install server dependencies (optional)
cd server && npm install
```

### Starting the Application
```bash
# Start the React development server
npm start

# In another terminal, start the optional server (for file saving)
cd server && npm start
```

### Access Points
- **Main Application**: http://localhost:3000
- **Server API**: http://localhost:9000

## Application Features

### Core Functionality
1. **Data Source Management**
   - Add and configure data sources (Web, iOS, Android, Server apps)
   - Generate unique write keys for data collection
   - Enable/disable sources

2. **Destination Management**
   - Connect to 100+ destinations (Analytics, Marketing, Data Warehouses)
   - Configure API keys, tracking IDs, and other settings
   - Enable/disable destinations

3. **Visual Connection Management**
   - Drag-and-drop interface to connect sources to destinations
   - Real-time visual representation of data flow
   - Connection status validation

4. **Configuration Export/Import**
   - Export workspace configurations as JSON
   - Import existing configurations
   - Local storage for all configurations

### Supported Destinations
- **Analytics**: Google Analytics, Mixpanel, Amplitude, PostHog
- **Marketing**: Facebook Pixel, Google Ads, Mailchimp, Braze
- **Data Warehouses**: Snowflake, BigQuery, S3, Redshift
- **Customer Engagement**: Intercom, Customer.io, Zendesk
- **And many more...**

## Technical Architecture

### Frontend
- **React 16** with TypeScript
- **MobX** for state management
- **Ant Design** for UI components
- **Styled Components** for styling
- **React Router** for navigation

### Backend (Optional)
- Simple **Express.js** server
- Serves React app and handles file operations
- Runs on port 9000

### Key Components
- `Connections`: Main dashboard with visual source-destination mapping
- `Sources`: Add/edit data sources
- `Destinations`: Configure destination integrations
- `Sidebar`: Navigation between sections

## Troubleshooting

### Common Issues

1. **OpenSSL Errors**
   - Ensure you're using the modified start script with `--openssl-legacy-provider`
   - This flag is required for Node.js v17+ compatibility

2. **Build Failures**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Ensure you're using Node.js v14 or higher

3. **Port Conflicts**
   - Frontend runs on port 3000, backend on port 9000
   - Change ports in package.json if needed

### Development Notes
- All configurations are stored in browser's local storage
- No external database required
- Can be deployed as a static web application
- Server component is optional and only needed for file saving

## File Structure
```
├── src/
│   ├── components/          # React components
│   ├── stores/             # MobX state management
│   ├── services/           # API and utility services
│   └── css/               # Styling files
├── server/                # Optional Express server
├── public/                # Static assets
└── package.json          # Dependencies and scripts
```

## Security Considerations
- This is a deprecated application with known vulnerabilities
- Do not use in production environments
- All data is stored locally in browser storage
- No authentication or authorization mechanisms

## License
See original LICENSE file for details.

## Support
This application is no longer maintained. For current RudderStack solutions, visit [rudderstack.com](https://rudderstack.com).
