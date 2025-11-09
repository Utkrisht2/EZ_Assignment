# EZ Labs Assignment - Varnan Home Page

A fully responsive, single-page React application featuring a modern portfolio/home page design with integrated contact form and API functionality. Built with React.js, Tailwind CSS, and Framer Motion for animations.

## 🎨 Design Reference

- **Figma Design:** [EZ Labs Assignment - Figma](https://www.figma.com/design/1EUuNvrVUVWuYkTG0OmpMj/EZ-Labs-Assignment?node-id=0-1&t=WoUIFHGYARdd1lg0-1)
- **Live Demo:** [Deployed Application](#) *(Add your deployed URL here)*

## ✨ Features

- **Fully Responsive Design** - Optimized for mobile, tablet, mini desktop, and desktop devices
- **Modern UI/UX** - Clean, professional design with smooth animations
- **Contact Form Integration** - Functional contact form with API integration
- **Form Validation** - Frontend validation for required fields and email format
- **Smooth Animations** - Framer Motion integration for enhanced user experience
- **Single Page Application** - All content on one page with smooth scrolling

## 🚀 Tech Stack

- **Frontend Framework:** React.js (Vite recommended)
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **Form Validation:** Custom frontend validation
- **API Integration:** Fetch API with async/await
- **Build Tool:** Create React App / Vite

## 📋 API Integration

### Contact Form Endpoint
- **URL:** `https://vernanbackend.ezlab.in/api/contact-us/`
- **Method:** `POST`
- **Content-Type:** `application/json`

### Request Format
```json
{
  "name": "Test user",
  "email": "testuser@gmail.com",
  "phone": "908765498",
  "message": "This is a message"
}
```

### Success Response (200)
```json
{
  "created_at": "2025-10-10T05:27:59.371578Z",
  "email": "testuser@gmail.com",
  "id": 49,
  "message": "This is a message",
  "name": "Test user",
  "phone": "908765498",
  "updated_at": "2025-10-10T05:27:59.371598Z"
}
```

## 🎯 Form Validation Features

- **Empty Form Prevention** - All fields are required
- **Email Validation** - Proper email format validation
- **Success Feedback** - "Form Submitted" message on successful submission
- **Error Handling** - User-friendly error messages
- **Loading States** - Visual feedback during form submission

## 🏗️ Project Structure

```
src/
├── components/          # React components
│   ├── HeroSection.jsx
│   ├── AboutUs.jsx
│   ├── Services.jsx
│   ├── Portfolio.jsx
│   ├── ContactForm.jsx
│   ├── NavBar.jsx
│   └── ...
├── assets/             # Images and media files
├── utils/              # Utility functions and animations
│   └── motion.ts       # Framer Motion configurations
├── App.jsx             # Main application component
├── index.js            # Application entry point
└── index.css           # Global styles and Tailwind imports
```

## 🚀 Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Utkrisht2/EZ_Assignment.git
   cd EZ_ASSIGNMENT-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   yarn start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the application.

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (irreversible)

## 📱 Responsive Design

The application is fully responsive and optimized for:
- **Mobile devices** (320px - 768px)
- **Tablets** (768px - 1024px)
- **Mini desktops** (1024px - 1280px)
- **Desktop** (1280px and above)

## 🎨 Customization

### Color Scheme
The application uses a modern color palette that can be customized in the Tailwind configuration file.

### Animations
Framer Motion animations are configured in `src/utils/motion.ts` and can be easily modified.

### Content
All content can be updated directly in the component files without affecting the overall structure.

## 🌟 Creative Enhancements

- **Smooth Scroll Navigation** - Enhanced navigation experience
- **Hover Effects** - Interactive elements with hover states
- **Loading Animations** - Visual feedback for form submissions
- **Mobile-First Design** - Optimized for mobile users
- **Clean Typography** - Professional font choices and spacing

## 📝 Deployment

### Deploy to Vercel
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy with automatic builds

### Deploy to Netlify
1. Build your project: `npm run build`
2. Drag and drop the `build` folder to Netlify
3. Configure environment variables if needed

### Deploy to GitHub Pages
1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add homepage to package.json
3. Add deploy scripts
4. Run: `npm run deploy`

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Known Issues

- Add any known issues here
- List any browser-specific compatibility notes
- Mention any API limitations or requirements

## 📞 Support

For support, please open an issue in the GitHub repository or contact the development team.

## 🏆 Project Status

✅ **Completed Features:**
- Responsive home page design
- Contact form with validation
- API integration
- Framer Motion animations
- Mobile optimization

🔄 **In Progress:**
- Performance optimizations
- Additional browser testing

## 📄 License

This project is part of the EZ Labs assignment and is licensed under the terms specified by the organization.

---




