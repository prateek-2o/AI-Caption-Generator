# AI Caption Generator

A beautiful, responsive Next.js web application that generates catchy social media captions using the HuggingFace Inference API. Perfect for Instagram, TikTok, and YouTube content creators.

![AI Caption Generator](https://via.placeholder.com/800x400/667eea/ffffff?text=AI+Caption+Generator)

## ✨ Features

- 🤖 **AI-Powered Caption Generation** - Uses HuggingFace's text generation models
- 🎨 **Beautiful UI** - Clean, minimal design with pastel gradient background
- 📱 **Mobile Responsive** - Optimized for all device sizes
- 🎭 **Multiple Tones** - Funny, Motivational, Romantic, Trendy, Professional
- 📋 **Copy to Clipboard** - One-click caption copying
- 💾 **History Storage** - Saves last 5 generated captions in localStorage
- ⚡ **Fast & Lightweight** - Built with Next.js 14 and TypeScript
- 🚀 **Vercel Ready** - Deploy with a single click

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: CSS3 with modern features (backdrop-filter, gradients)
- **API**: HuggingFace Inference API
- **Deployment**: Vercel
- **Package Manager**: npm

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ installed
- A HuggingFace account and API key

### 1. Clone and Install

\`\`\`bash
# Clone the repository
git clone <your-repo-url>
cd ai-caption-generator

# Install dependencies
npm install
\`\`\`

### 2. Environment Setup

\`\`\`bash
# Copy the environment template
cp .env.local.example .env.local

# Edit .env.local and add your HuggingFace API key
HUGGINGFACE_API_KEY=your_actual_api_key_here
\`\`\`

**Get your HuggingFace API key:**
1. Go to [HuggingFace Settings](https://huggingface.co/settings/tokens)
2. Create a new token with "Read" permissions
3. Copy the token and paste it in your `.env.local` file

### 3. Run Locally

\`\`\`bash
# Start the development server
npm run dev

# Open http://localhost:3000 in your browser
\`\`\`

## 🌐 Deployment

### Deploy to Vercel (Recommended)

1. **Push to GitHub**
   \`\`\`bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   \`\`\`

2. **Deploy with Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import your GitHub repository
   - Add environment variable: `HUGGINGFACE_API_KEY`
   - Click "Deploy"

3. **Environment Variables in Vercel**
   - Go to your project settings
   - Add `HUGGINGFACE_API_KEY` with your actual API key
   - Redeploy if needed

### Alternative Deployment Options

**Netlify:**
\`\`\`bash
# Build the project
npm run build

# Deploy the .next folder to Netlify
\`\`\`

**Docker:**
\`\`\`dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
\`\`\`

## 📁 Project Structure

\`\`\`
ai-caption-generator/
├── app/
│   ├── api/
│   │   └── generate-caption/
│   │       └── route.ts          # API endpoint for caption generation
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout with SEO meta tags
│   └── page.tsx                  # Main page component
├── .env.local.example            # Environment variables template
├── next.config.js                # Next.js configuration
├── package.json                  # Dependencies and scripts
├── README.md                     # This file
├── tsconfig.json                 # TypeScript configuration
└── vercel.json                   # Vercel deployment configuration
\`\`\`

## 🎯 Usage

1. **Enter Keywords**: Type your desired keywords (e.g., "beach", "love", "motivation")
2. **Select Tone**: Choose from Funny, Motivational, Romantic, Trendy, or Professional
3. **Generate**: Click "Generate Caption" and wait for the AI to create your caption
4. **Copy**: Use the "Copy Caption" button to copy to clipboard
5. **History**: View and reuse your last 5 generated captions

## 🔧 Configuration

### Customizing the AI Model

To use a different HuggingFace model, edit `app/api/generate-caption/route.ts`:

\`\`\`typescript
// Change this URL to use a different model
const response = await fetch(
  'https://api-inference.huggingface.co/models/your-preferred-model',
  // ... rest of the configuration
)
\`\`\`

### Styling Customization

The app uses CSS custom properties for easy theming. Edit `app/globals.css` to customize:

\`\`\`css
:root {
  --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --card-background: rgba(255, 255, 255, 0.95);
  --text-color: #333;
}
\`\`\`

## 🐛 Troubleshooting

### Common Issues

**API Key Not Working:**
- Verify your HuggingFace API key is correct
- Ensure the key has "Read" permissions
- Check that `.env.local` is in the project root

**Build Errors:**
- Run `npm install` to ensure all dependencies are installed
- Check Node.js version (requires 18+)

**Deployment Issues:**
- Verify environment variables are set in Vercel
- Check build logs for specific error messages

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

If you encounter any issues or have questions:

1. Check the troubleshooting section above
2. Open an issue on GitHub
3. Contact: [Your Email]

---

**Made with ❤️ by [Your Name]**

*Star this repository if you found it helpful!*
