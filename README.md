# Excel Format Converter

🚀 **Online Excel Format Converter** - Transform your Excel files with one click!

Convert Excel files from your format `(nm, em, ph)` to the required format `(phone number, name, email)` instantly.

## ✨ Features

- 📁 **Drag & Drop Upload** - Simply drag your Excel file onto the page
- ⚡ **Instant Conversion** - Real-time format transformation
- 💾 **Direct Download** - Get your converted file immediately
- 🔒 **Client-Side Processing** - All processing happens in your browser (no server uploads)
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- 🎨 **Beautiful UI** - Modern, intuitive interface

## 🚀 Quick Start

### Option 1: Use Online (Recommended)
Visit the live website: [Excel Converter](https://yourusername.github.io/excel-converter/)

1. Click to upload or drag your Excel file
2. Click "Convert & Download"
3. Your converted file downloads automatically

### Option 2: Run Locally
```bash
# Clone the repository
git clone https://github.com/yourusername/excel-converter.git
cd excel-converter

# Open in your browser
open index.html
# or right-click and select "Open with" your browser
```

## 📝 Supported Formats

### Input Format
Your current Excel file should have columns:
- `nm` - Name
- `em` - Email  
- `ph` - Phone

### Output Format
The converted file will have columns:
- `phone number`
- `name`
- `email`

### Flexible Column Names
The converter also recognizes alternative column names:
- `name`, `Name`, `NAME` instead of `nm`
- `email`, `Email`, `EMAIL` instead of `em`
- `phone`, `Phone`, `PHONE` instead of `ph`

## 🛠️ Customization

To modify the conversion rules, edit the `convertExcel()` function in `index.html`:

```javascript
const converted = jsonData.map(row => ({
    'phone number': row.ph || row.phone || '',
    'name': row.nm || row.name || '',
    'email': row.em || row.email || ''
}));
```

## 🌐 Deploy to GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings** → **Pages**
3. Set source to `main` branch and `/root` folder
4. Your site will be available at `https://yourusername.github.io/excel-converter/`

## 🔧 Technology Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with gradients and animations
- **JavaScript (Vanilla)** - Pure JS, no frameworks
- **XLSX.js** - Excel file reading/writing library

## 📦 No Dependencies Required

The converter uses only external CDN libraries - no npm packages or build process needed!

## 🐛 Troubleshooting

**Q: My file won't upload**
- Make sure it's an Excel file (.xlsx or .xls)
- Check that file size is reasonable

**Q: The conversion didn't work**
- Verify your column names match: `nm`, `em`, `ph` (or alternatives)
- Check for empty rows or special characters

**Q: Downloaded file is empty**
- Ensure your Excel has data in the expected columns

## 📄 License

MIT License - Feel free to use and modify!

## 🤝 Contributing

Found a bug or want to improve it? 
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 💬 Support

Have questions? Create an issue on GitHub or contact me directly.

---

**Made with ❤️**

Happy converting! 🎉
