# LeBron James Blog Post - React.js Application

A technical blog post about LeBron James built with React.js, featuring modern UI components and interactive elements.

## Features

- **Modern React Architecture**: Built with React 18 and functional components
- **Interactive Elements**: Expandable timeline sections and hover effects
- **Responsive Design**: Mobile-friendly layout that adapts to different screen sizes
- **Technical Writing**: In-depth analysis of LeBron James's career with statistical data
- **Performance Metrics**: Visual stat cards displaying key career statistics
- **Timeline Component**: Interactive career milestones with expandable details

## Technologies Used

- React 18.2.0
- Vite (Build tool and dev server)
- CSS3 (Modern styling with flexbox and grid)

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (typically `http://localhost:5173`)

## Build for Production

To create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
├── index.html          # Main HTML file
├── package.json        # Dependencies and scripts
├── vite.config.js     # Vite configuration
├── src/
│   ├── main.jsx       # React entry point
│   ├── App.jsx        # Main App component
│   ├── App.css        # App styles
│   ├── index.css      # Global styles
│   └── components/
│       ├── BlogPost.jsx    # Blog post component
│       └── BlogPost.css    # Blog post styles
└── README.md          # This file
```

## Key Components

### BlogPost Component
The main component that renders the blog post with:
- Header with title and metadata
- Statistics grid with career metrics
- Technical skills analysis
- Career evolution timeline
- Interactive achievements timeline
- Strategic impact analysis
- Conclusion section

## Customization

You can easily customize:
- Colors: Modify the color values in `BlogPost.css`
- Content: Edit the data arrays in `BlogPost.jsx`
- Layout: Adjust the CSS grid and flexbox properties
- Styling: Update the CSS classes to match your design preferences

## License

This project is open source and available for educational purposes.

