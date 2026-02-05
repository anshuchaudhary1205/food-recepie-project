# food-recepie-project
food recepie
# 🍳 Food Recipe Generator

A **production-ready web application** that generates complete recipes using AI (OpenAI API). Enter a food name, and the app will generate ingredients, step-by-step instructions, cooking time, and chef's tips!

## ✨ Features

- 🤖 **AI-Powered**: Uses OpenAI GPT-3.5-turbo to generate recipes
- 🎨 **Modern UI**: Beautiful, glassmorphic design with smooth animations
- 💻 **Desktop-First**: Optimized for PC/desktop experience
- ⚡ **Fast & Responsive**: Real-time recipe generation
- 🔒 **Secure**: API key stored safely in `.env` file
- 📱 **Mobile-Friendly**: Responsive design for all screen sizes
- ✅ **Production-Ready**: Clean, tested, error-handled code

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **AI**: OpenAI API (GPT-3.5-turbo)
- **Environment**: `.env` for secure configuration

## 📦 Project Structure

```
food-recipe-generator/
├── server/
│   ├── index.js                 # Express server & API routes
│   ├── package.json             # Node dependencies
│   ├── .env                     # Environment variables (KEEP SECRET)
│   └── .env.example             # Example environment file
│
├── client/
│   ├── index.html               # HTML structure
│   ├── style.css                # Beautiful UI styles
│   ├── script.js                # Frontend logic
│
└── README.md                    # This file
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** v14+ ([Download](https://nodejs.org/))
- **OpenAI API Key** ([Get one free](https://platform.openai.com/api-keys))
- **VS Code** (recommended editor)

### Step 1: Install Dependencies

```bash
# Navigate to server folder
cd server

# Install Node packages
npm install
```

**Expected output:**
```
added 50 packages in 8s
```

### Step 2: Configure Environment

1. Open `server/.env` file
2. Replace `your_openai_api_key_here` with your actual OpenAI API key
3. Save the file

**Example `.env`:**
```
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxx
PORT=5000
```

🔐 **Keep your API key secret!** Never share it or commit it to GitHub.

### Step 3: Start the Backend Server

From the `server/` folder:

```bash
npm start
```

**Expected output:**
```
✅ Server is running on http://localhost:5000
📝 Recipe endpoint: POST http://localhost:5000/generate-recipe
🏥 Health check: GET http://localhost:5000/health
```

### Step 4: Open the Frontend

1. Open `client/index.html` in your browser
   - **Option 1**: Double-click the file
   - **Option 2**: Right-click → "Open with" → Choose your browser
   - **Option 3**: Drag and drop into browser
   - **Option 4**: Use VS Code extension "Live Server"

## 💻 How to Use

1. **Enter a food name** (e.g., "Pasta Carbonara", "Butter Chicken", "Pad Thai")
2. **Click "Generate Recipe"** or press **Enter**
3. **Wait for AI** to generate your recipe (takes ~5-10 seconds)
4. **View the complete recipe** with:
   - Ingredients list
   - Step-by-step instructions
   - Cooking time
   - Serving size
   - Difficulty level
   - Chef's tips
5. **Generate another recipe** by clicking "Create Another Recipe"

## 🔧 Configuration

### Change Server Port

Edit `server/.env`:

```
PORT=3000
```

Then update `client/script.js`:

```javascript
const API_URL = 'http://localhost:3000';
```

### Use Different AI Model

Edit `server/index.js` and change:

```javascript
model: 'gpt-4'  // Change from gpt-3.5-turbo to gpt-4
```

## 🐛 Troubleshooting

### Error: "Backend server not running"

**Solution:**
1. Make sure you're in the `server/` folder
2. Run `npm install` (one time)
3. Run `npm start`
4. Check if server says "✅ Server is running"

### Error: "Invalid OpenAI API key"

**Solution:**
1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Create a new API key
3. Copy and paste it into `server/.env`
4. Restart the server (`npm start`)

### Error: "CORS error" or "Failed to fetch"

**Solution:**
- Make sure the backend server is running in the `server/` folder
- Check that `API_URL` in `client/script.js` matches your server URL
- Try refreshing the page (Ctrl+R)

### Error: "npm command not found"

**Solution:**
- Install Node.js from [nodejs.org](https://nodejs.org/)
- Restart VS Code after installation
- Open a new terminal and try again

### Error: "Port 5000 already in use"

**Solution:**
- Edit `server/.env` and change `PORT=5000` to `PORT=5001`
- Update `client/script.js` API_URL to `http://localhost:5001`
- Restart the server

## 📚 API Documentation

### Endpoint: `POST /generate-recipe`

**Request:**
```json
{
  "foodName": "Chocolate Cake"
}
```

**Response:**
```json
{
  "success": true,
  "recipe": {
    "title": "Classic Chocolate Cake",
    "servings": "8-10 servings",
    "cookingTime": "45 minutes",
    "difficulty": "Medium",
    "ingredients": [
      "2 cups all-purpose flour",
      "1 cup sugar",
      "..."
    ],
    "instructions": [
      "Preheat oven to 350°F",
      "Mix dry ingredients...",
      "..."
    ],
    "tips": [
      "Use room temperature eggs...",
      "..."
    ]
  }
}
```

**Error Response:**
```json
{
  "error": "Please provide a valid food name."
}
```

## 📈 Performance Tips

1. **API Costs**: Each recipe generation costs ~$0.001-$0.003 (GPT-3.5-turbo)
2. **Rate Limiting**: OpenAI has rate limits; space out requests if needed
3. **Caching**: Consider caching popular recipes to save API calls

## 🎨 Customization

### Change Colors

Edit `client/style.css`:

```css
:root {
  --primary-color: #ff6b6b;      /* Main red color */
  --secondary-color: #4ecdc4;    /* Teal color */
  --accent-color: #ffe66d;       /* Yellow color */
  /* ... more colors ... */
}
```

### Modify Prompt

Edit `server/index.js` and change the `prompt` variable to customize recipe format.

## 📝 License

Open source and free to use. No attribution required.

## 🤝 Support

- 📧 Email: anshuchaudhary1205@gmail.com

---

**Made with ❤️ by Your Team**

Happy cooking! 🍳
