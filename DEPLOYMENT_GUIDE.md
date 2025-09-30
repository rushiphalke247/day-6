# GitHub Pages Deployment Guide

## Step-by-Step Instructions for Hosting Your Static Website

### Prerequisites
- GitHub account
- Git installed on your computer
- Your static website files ready

### 1. Create a New GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Choose a repository name (e.g., `my-static-website`)
5. Make sure it's set to "Public"
6. **DO NOT** initialize with README (we already have one)
7. Click "Create repository"

### 2. Initialize Local Git Repository

Open your terminal/command prompt in the `static-website` folder and run:

  
# Initialize git repository
git init

# Add all files to staging
git add .

# Create first commit
git commit -m "Initial commit: Add static website files"

# Add your GitHub repository as remote origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Set the main branch and push
git branch -M main
git push -u origin main

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on the "Settings" tab (top right of the repository page)
3. Scroll down to find "Pages" in the left sidebar
4. Click on "Pages"
5. Under "Source", select "Deploy from a branch"
6. Choose "main" as the branch
7. Choose "/ (root)" as the folder
8. Click "Save"

### 4. Access Your Live Website

- GitHub will provide you with a URL like: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`
- It may take a few minutes for the site to be available
- You'll see a green checkmark when deployment is successful

### 5. Making Updates

To update your website:

  
# Make your changes to HTML/CSS files
# Then commit and push:

git add .
git commit -m "Update website content"
git push origin main
   

Your changes will be automatically deployed to GitHub Pages!

### Troubleshooting

**Site not loading?**
- Wait 5-10 minutes after first deployment
- Check that your main file is named `index.html`
- Ensure your repository is public

**CSS not loading?**
- Check that your CSS file path in HTML is correct
- Make sure `styles.css` is in the same folder as `index.html`

**Custom Domain (Optional)**
- You can use a custom domain by adding a `CNAME` file
- Add your domain in the Pages settings

### Tips for Success

1. **File Structure**: Keep `index.html` in the root directory
2. **Links**: Use relative paths for CSS, images, and other assets
3. **Testing**: Test your site locally before pushing
4. **Updates**: Changes may take a few minutes to appear live

### Example Repository Structure

   
your-repo/
├── index.html          # Main page (required)
├── styles.css          # Your CSS file
├── images/            # Image folder (if needed)
├── README.md          # Documentation
└── .gitignore         # Git ignore file
   

### Next Steps

- Customize the content in `index.html`
- Modify colors and styling in `styles.css`
- Add more pages by creating additional HTML files
