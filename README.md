# My Static Website - GitHub Pages Demo

A modern, responsive static website hosted on GitHub Pages demonstrating clean HTML5, CSS3, and modern web development practices.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern CSS**: Uses CSS Grid, Flexbox, and CSS animations
- **Clean Typography**: Google Fonts integration for beautiful text
- **Smooth Animations**: Subtle hover effects and scroll animations
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **GitHub Pages Ready**: Optimized for GitHub Pages deployment

## Live Demo

Visit the live website: [Your GitHub Pages URL will be here]

## Project Structure
static-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── README.md          # This file
└── .gitignore         # Git ignore rules

## Local Development

1. Clone this repository:
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

2. Navigate to the project directory:
   cd YOUR_REPO_NAME
    

3. Open `index.html` in your browser or use a local server:
    
   # Using Python (if installed)
   python -m http.server 8000
   
   # Using Node.js (if you have live-server installed)
   npx live-server
    

## GitHub Pages Deployment

### Step-by-Step Guide:

1. **Create a new repository** on GitHub
2. **Upload your files** to the repository
3. **Go to Settings** → **Pages**
4. **Select Source**: Deploy from a branch
5. **Choose Branch**: main
6. **Choose Folder**: / (root)
7. **Save** and wait for deployment

Your site will be available at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

### Alternative: Using Git Commands

 
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Add static website"

# Add remote origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
 

## Customization

### Colors
The website uses a modern color palette. You can customize colors in `styles.css`:

 
/* Primary colors */
--primary-blue: #2563eb;
--gradient-start: #667eea;
--gradient-end: #764ba2;

/* Text colors */
--text-dark: #1e293b;
--text-medium: #64748b;
 

### Fonts
Currently using Inter from Google Fonts. To change fonts, update the link in `index.html` and the font-family in `styles.css`.

### Content
- Update the content in `index.html`
- Modify the hero section, about section, and projects
- Add your own contact information

## Technologies Used

- **HTML5**: Semantic markup and modern standards
- **CSS3**: Grid, Flexbox, animations, and responsive design
- **JavaScript**: Smooth scrolling and interactive effects
- **Google Fonts**: Inter font family
- **GitHub Pages**: Free hosting service

## Performance Features

- Optimized images and assets
- Minimal JavaScript for better loading
- CSS animations for smooth interactions
- Mobile-first responsive design

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
