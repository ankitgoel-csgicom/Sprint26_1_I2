# Sprint Report - Customer India 26.1 I2

An interactive, modern sprint report webpage with beautiful UI and animations.

## 📁 Project Structure

```
├── index.html           # Main HTML file
├── styles.css           # All CSS styles and animations
├── script.js            # JavaScript functionality
├── README.md            # This file
├── burndown26.1.I2.png  # Burndown chart image
└── Adhoc26.1.I2.png     # Ad-hoc items image
```

## 🚀 Deploying to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name your repository (e.g., `sprint-report`)
   - Make it Public
   - Don't initialize with README (we already have files)
   - Click "Create repository"

2. **Upload your files**
   - On the repository page, click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `styles.css`
     - `script.js`
     - `README.md`
     - `burndown26.1.I2.png`
     - `Adhoc26.1.I2.png`
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to your repository Settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

4. **Access your site**
   - Wait 1-2 minutes for deployment
   - Your site will be available at: `https://yourusername.github.io/sprint-report/`

### Method 2: Using Git Command Line

1. **Initialize git repository**
   ```bash
   git init
   git add index.html styles.css script.js README.md burndown26.1.I2.png Adhoc26.1.I2.png
   git commit -m "Initial commit: Sprint Report 26.1 I2"
   ```

2. **Connect to GitHub**
   ```bash
   git remote add origin https://github.com/yourusername/sprint-report.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages** (follow step 3 from Method 1)

## ✨ Features

### 7 Interactive Slides:
1. **📊 Sprint Stats** - Comprehensive sprint statistics and metrics
2. **📈 Burndown Chart** - Visual burndown chart for the sprint
3. **🎯 Ad-hoc Items** - Ad-hoc items picked during the sprint
4. **⚡ Velocity Chart** - Detailed velocity metrics for I1 and I2
5. **📉 Trends** - Performance trends visualization for both iterations
6. **📝 Major Stories** - All major JIRA stories with links
7. **🏆 Wall of Fame** - Team recognition and achievements

### Key Features:
- ✨ Beautiful gradient animations
- 📱 Fully responsive design
- ⌨️ Keyboard navigation (Arrow keys)
- 🎨 Modern UI with hover effects
- 🚀 Fast loading and smooth transitions
- 📊 Embedded sprint charts and metrics

## 🎮 Usage

### Navigation:
- Click the navigation buttons at the top
- Use **Arrow Left/Right** keys to navigate between slides
- Scroll to view more content on each slide
- All sprint data, charts, and images are embedded and ready to view

## 🛠️ Customization

### To modify the content:
1. Edit `index.html` for content changes
2. Edit `styles.css` for styling changes
3. Edit `script.js` for functionality changes

### To change colors:
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    /* ... more variables */
}
```

## 📊 Sprint Information

- **Sprint**: Customer India – 26.1 I2
- **Period**: 12/Nov/25 - 26/Nov/25
- **Commitment**: 39 Story Points
- **Delivered**: 37 Story Points
- **Success Rate**: 94.87%

## 🌟 Team Achievements

- Nikhil - ASCFTR-10019 Multiple Service Addresses spike
- Raj - ASCFTR-10983 Disconnect Hooks spike & SQL fixes
- Suraj & Pavan - Promoters and advanced users of Cursor AI
- Suraj - Effective defect triaging in I2
- Ambika - Quick Telenor workflow defect resolution
- Gargi - Creative solution for Usage Event Audit process
- Pravar - Impressive ramp-up and consistent delivery
- Harshita - Super buddy and mentor for Pravar
- Amey - ASCFTR-11017 delivery with solution exploration
- Whole Team - 95%+ delivery in I2 with tight timelines

## 📝 License

This project is created for internal sprint reporting purposes.

## 🤝 Support

For any issues or questions, please contact your team lead.

---

Made with ❤️ using HTML, CSS, and JavaScript
