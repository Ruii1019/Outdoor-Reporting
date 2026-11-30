# FieldNote – Outdoor Reporting

FieldNote is a Progressive Web App (PWA) designed to help users record and manage maintenance issues in parks, paths and other outdoor spaces. Users can create reports, add photos and location details, update report statuses and manage records through a simple interface.

## Features

- View all maintenance reports and dashboard summary counts.
- Create, view, edit and delete reports.
- Search reports by text and filter them by status.
- Add report locations using the browser Geolocation API.
- Capture or upload photos using the device camera or file input.
- Store report data locally using IndexedDB, with a Local Storage fallback.
- Create and manage reports while offline.
- Queue offline changes and synchronise them when the device reconnects.
- Connect to a backend API built with Node.js and Express.
- Store server-side report data using SQLite.
- Install the application as a PWA on supported devices.

## Technologies

- React
- JavaScript
- Vite
- Node.js
- Express
- SQLite
- IndexedDB
- Local Storage
- Browser Geolocation API
- MediaDevices API
- vite-plugin-pwa

## Requirements

Make sure Node.js and npm are installed before running the project.

## Installation

Clone the repository:

```bash
git clone https://github.com/Ruii1019/Outdoor-Reporting.git
cd Outdoor-Reporting
```

Install the dependencies:

```bash
npm install
```

## Configuration

The project includes an `.env.example` file.

If environment configuration is required, create a `.env` file in the project root and configure the API URL:

```env
VITE_API_URL=http://localhost:5001
```

## Running the project

Start the backend server:

```bash
npm run server
```

Then open another terminal and start the frontend:

```bash
npm run dev
```

Open the local address displayed in the terminal, usually:

`http://localhost:5173`

The backend API runs locally on port 5001.

## User Guide

1. Open FieldNote in a browser.
2. View the dashboard to check the current report summary.
3. Select the option to create a new report.
4. Enter the report title, description and category.
5. Add a photo or use the camera capture option if supported.
6. Use the location function to add the current geographical coordinates.
7. Save the report.
8. Use the search and status filters to find specific reports.
9. Open a report to edit its details or update its status.
10. Delete a report when it is no longer needed.

## Data Storage and Offline Support

FieldNote uses IndexedDB to store report data on the device. Local Storage is provided as a fallback when IndexedDB is unavailable.

When the application is offline, report changes can be added to a pending synchronisation queue. When the device reconnects, the application attempts to synchronise these changes with the backend API.

## Deployment

- **Frontend:** https://outdoor-reporting-five.vercel.app
- **Backend:** https://outdoor-reporting.onrender.com
- **Source code:** https://github.com/Ruii1019/Outdoor-Reporting

## Permissions and Browser Support

Location and camera features require user permission. Their availability depends on the browser, device and security context. HTTPS or localhost is normally required for these browser APIs.

## Future Improvements

Possible future improvements include a more detailed administration interface, stronger server-side data persistence, improved error handling and additional accessibility features.

## Project Summary

FieldNote combines report management, device APIs, local data storage, offline synchronisation and PWA functionality in one application. It demonstrates how a web application can support outdoor maintenance reporting across different devices and network conditions.