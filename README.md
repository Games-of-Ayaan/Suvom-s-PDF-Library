# Suvom's PDF Library

A simple, elegant web-based PDF library for organizing and viewing your story collection. Upload PDFs with metadata and browse them in a clean, dark-themed interface.

## Features

- **Upload PDFs**: Add stories with title, genre/tags, and description
- **Search Functionality**: Real-time search through story titles and metadata
- **PDF Viewer**: Built-in PDF viewing using browser's embed functionality
- **Responsive Design**: Works on desktop and mobile devices
- **Dark Theme**: Easy on the eyes with a modern dark interface
- **No Backend Required**: Pure client-side application using HTML5 File API

## Getting Started

1. Download or clone the `index.html` file
2. Open it in any modern web browser
3. Start adding your PDF stories to the library

## How to Use

### Adding Stories
1. Fill in the story details:
   - **Title**: Name of your story (required)
   - **Genre/Tags**: Category or tags for organization
   - **Description**: Brief summary of the story
2. Select a PDF file from your device
3. Click "Add to Library"

### Viewing Stories
- Click on any story card to open the PDF viewer
- Use the "← Back to Library" link to return to the main view

### Searching
- Use the search bar at the top to filter stories by title, genre, or description
- Search is case-insensitive and updates in real-time

## Technical Details

- **Pure HTML/CSS/JavaScript**: No external dependencies
- **File Storage**: Uses `URL.createObjectURL()` for temporary file access
- **Responsive Grid**: CSS Grid layout adapts to screen size
- **Browser Compatibility**: Works in all modern browsers that support:
  - HTML5 File API
  - PDF embed functionality
  - CSS Grid

## Limitations

- Stories are stored in browser memory only (not persistent)
- PDF files are loaded temporarily and won't persist after page refresh
- File size limited by browser memory constraints
- No server-side storage or user accounts

## Browser Support

- Chrome 60+
- Firefox 52+
- Safari 10+
- Edge 16+

## Customization

The interface can be easily customized by modifying the CSS variables in the `<style>` section:

- Colors: Update the color scheme by changing hex values
- Layout: Modify grid template columns for different card sizes
- Typography: Change font family and sizes

## License

© Suvom · Synthrix Studio

## Future Enhancements

Potential improvements could include:
- Local storage persistence
- Export/import library functionality
- PDF bookmarking
- Advanced filtering options
- Drag-and-drop upload interface