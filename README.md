# OpenBIS Storage WebApp

A modular frontend application for managing physical storage areas within an OpenBIS system. This tool supports spatial organization, barcode-based tracking, and visual inventory management via a drag-and-drop interface.

## Features

- **Visual storage layout**
  - Define rooms, cabinets, drawers, and other containers
  - Use an interactive drag-and-drop interface to position items
  - Layouts are stored and linked to OpenBIS `STORAGE_LOCATION` properties

- **OpenBIS integration**
  - Associate physical locations with OpenBIS samples or instruments
  - Link items using custom properties or existing metadata structures

- **Barcode support**
  - Generate and scan barcodes to identify samples and storage units
  - Define custom barcode formats to reflect lab-specific structures

- **Inventory functionality**
  - Compare OpenBIS entries with physical storage locations
  - Identify missing, misplaced, or extra items
  - Export inventory reports

- **Layout configuration**
  - Supports grid-based and flexible positioning models
  - Customizable dimensions, labels, and nesting rules

- **User permissions**
  - Honors OpenBIS project/sample access restrictions
  - Read-only or restricted modes possible for student/staff access

## Technology Stack

- **Frontend**: React (using Mantine UI)
- **Backend**: None – the app connects directly to the OpenBIS JavaScript API
- **Authentication**: QR-code login or session-based login depending on OpenBIS configuration

## Getting Started

```bash
git clone https://github.com/YOUR_USER/openbis-storage-webapp.git
cd openbis-storage-webapp
npm install
npm run dev
