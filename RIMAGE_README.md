# Rimage - Image Manipulation Program

## Overview

Rimage is a fork of GIMP (GNU Image Manipulation Program) that has been rebranded and customized for Rajnikant Dhar Dwivedi's portfolio. This project demonstrates the ability to customize and extend open-source software while maintaining its core functionality.

## Changes Made

### 1. Project Rebranding
- **Project Name**: Changed from "GIMP" to "Rimage"
- **Full Name**: "Rimage Image Manipulation Program"
- **Command**: Changed from `gimp-3.1` to `rimage-3.1`
- **Desktop Name**: Updated to `rimage`

### 2. About Dialog Updates
- Updated copyright to show "Rajnikant Dhar Dwivedi" as the creator
- Changed website link to point to Rajnikant's portfolio
- Added footer with "Made by Rajnikant Dhar Dwivedi" and portfolio link
- Removed references to original GIMP contributors

### 3. Welcome Dialog Enhancements
- **Recent Blog Posts Section**: Automatically fetches and displays latest blog posts from Rajnikant's blog
- **UPI Donation Integration**: Added "Donate via UPI" button with:
  - Direct UPI payment intent link for mobile apps
  - Fallback QR code dialog for desktop users
  - Support for PhonePe, GPay, Paytm, and other UPI apps

### 4. Contributor Information
- Updated `authors.xml` to only include Rajnikant Dhar Dwivedi as the creator
- Removed all original GIMP contributors from the about dialog
- Generated new `authors.h` file through XSLT transformation

### 5. Dependencies Added
- **libsoup**: For HTTP requests to fetch blog posts
- **json-glib**: For parsing JSON responses from blog API

## Technical Implementation

### Blog Fetching
The welcome dialog now includes a "Recent Blog Posts" section that:
- Makes HTTP requests to `https://rajnikantdhardwivedi-mu.vercel.app/api/blog`
- Parses JSON response to display blog post titles and dates
- Limits display to 5 most recent posts
- Provides clickable links to open blog posts in default browser

### UPI Donation
The donation system includes:
- UPI payment intent URL: `upi://pay?pa=rajnikantdhardwivedi-4@okaxis&pn=Rajnikant%20Dhar%20Dwivedi&cu=INR`
- Fallback QR code dialog for desktop users
- Copyable UPI ID for manual payment

### Build System Updates
- Updated `meson.build` to include new dependencies
- Modified desktop file generation
- Updated version information and project URLs

## Building and Running

### Prerequisites
- All original GIMP dependencies
- libsoup-2.4 >= 2.60.0
- json-glib-1.0 >= 1.2.6

### Build Instructions
```bash
# Configure the build
meson setup builddir

# Build the project
ninja -C builddir

# Install (optional)
ninja -C builddir install
```

### Running
```bash
# Run Rimage
./builddir/app/rimage-3.1
```

## API Requirements

For the blog fetching feature to work, you need to set up an API endpoint at `https://rajnikantdhardwivedi-mu.vercel.app/api/blog` that returns JSON in this format:

```json
{
  "posts": [
    {
      "title": "Blog Post Title",
      "url": "https://example.com/blog-post",
      "date": "2024-01-15"
    }
  ]
}
```

## Notes

- The project maintains all original GIMP functionality
- No core features have been removed or broken
- The build system has been updated to include new dependencies
- All branding has been consistently updated throughout the application
- The project follows the same license as the original GIMP

## License

This project is based on GIMP and follows the same GNU General Public License v3. All modifications are also released under the same license.

## Contact

For questions about this fork, contact Rajnikant Dhar Dwivedi at his portfolio: https://rajnikantdhardwivedi-mu.vercel.app/
