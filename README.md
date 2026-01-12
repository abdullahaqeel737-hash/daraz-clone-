# Daraz Clone - eCommerce Website

A modern, responsive eCommerce website built with React and Tailwind CSS, featuring product browsing, filtering, search functionality, and shopping cart with localStorage persistence.

## 🚀 Live Demo

**Live Site:** [Your Netlify URL will go here]
**GitHub Repository:** [Your GitHub URL will go here]

## 📋 Features

### Core Features
- ✅ **Product Listing**: Responsive grid layout displaying products from Fake Store API
- ✅ **Product Details**: Modal view with detailed product information
- ✅ **Search Functionality**: Real-time search across product titles and descriptions
- ✅ **Category Filtering**: Filter products by categories (electronics, jewelry, men's clothing, women's clothing)
- ✅ **Shopping Cart**: Add to cart with localStorage persistence
- ✅ **Responsive Design**: Mobile-first design that works on all devices
- ✅ **Icons Integration**: React Icons used throughout the interface
- ✅ **Loading States**: Smooth loading indicators
- ✅ **Error Handling**: Graceful error handling for API failures

### Bonus Features
- ✅ **Cart Persistence**: Shopping cart data persists using localStorage
- ✅ **Product Ratings**: Star rating display with count
- ✅ **Hover Effects**: Smooth animations and transitions
- ✅ **Cart Counter**: Real-time cart item counter in header

## 🛠️ Technologies Used

- **React 18** - Frontend framework
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **React Icons** - Icon library
- **Fake Store API** - Product data source

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone [your-repo-url]
   cd daraz-clone
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

## 🏗️ Project Structure

```
daraz-clone/
├── public/
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── ProductCard.jsx
│   │   ├── ProductModal.jsx
│   │   ├── CategoryFilter.jsx
│   │   └── LoadingSpinner.jsx
│   ├── hooks/
│   │   └── useProducts.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## 🎨 Design Features

### Responsive Breakpoints
- **Mobile**: < 640px (1 column grid)
- **Tablet**: 640px - 1024px (2-3 column grid)
- **Desktop**: > 1024px (4 column grid)

### Color Scheme
- **Primary**: #f85606 (Daraz Orange)
- **Secondary**: #f57c00 (Hover Orange)
- **Background**: #f9fafb (Light Gray)

### Components Overview

#### Header Component
- Sticky navigation with search bar
- Cart counter with badge
- Responsive design with mobile-friendly layout

#### ProductCard Component
- Product image with hover zoom effect
- Star rating display
- Category badge
- Add to cart functionality
- Click to view details

#### ProductModal Component
- Full product details view
- Large product image
- Complete description
- Add to cart from modal
- Responsive modal design

#### CategoryFilter Component
- Dynamic category buttons
- Active state styling
- "All Products" option

## 📱 Screenshots

### Desktop View
![Desktop Homepage](screenshots/desktop-home.png)
*Product grid layout on desktop*

![Product Modal](screenshots/product-modal.png)
*Product detail modal view*

### Mobile View
![Mobile Homepage](screenshots/mobile-home.png)
*Responsive mobile layout*

![Mobile Search](screenshots/mobile-search.png)
*Mobile search functionality*

## 🚀 Deployment Instructions

### Deploy to Netlify

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Connect to Netlify**
   - Login to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Select your GitHub repository
   - Configure build settings:
     - **Build command**: `npm run build`
     - **Publish directory**: `dist`
   - Click "Deploy site"

3. **Custom Domain (Optional)**
   - Go to Site settings > Domain management
   - Add custom domain if desired

## 🧪 Testing

The application includes:
- Error boundary for API failures
- Loading states for better UX
- Form validation for search
- Responsive design testing across devices

## 📊 Performance Optimizations

- **Lazy Loading**: Images load on demand
- **Component Optimization**: Efficient re-rendering
- **Bundle Optimization**: Vite's optimized build process
- **CSS Optimization**: Tailwind's purge functionality

## 🔧 API Integration

**Endpoint**: `https://fakestoreapi.com/products`

**Data Structure**:
```json
{
  "id": 1,
  "title": "Product Name",
  "price": 109.95,
  "description": "Product description...",
  "category": "men's clothing",
  "image": "https://...",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}
```

## 🎯 Assignment Requirements Checklist

- ✅ React project setup with Vite
- ✅ Tailwind CSS configuration
- ✅ Product data fetching with useEffect
- ✅ Responsive grid layout
- ✅ Product cards with all required fields
- ✅ Product detail modal
- ✅ Category filtering
- ✅ Search functionality
- ✅ React Icons integration
- ✅ Mobile responsive design
- ✅ Netlify deployment ready
- ✅ Public GitHub repository
- ✅ Comprehensive README
- ✅ Bonus: localStorage cart functionality

## 👨‍💻 Developer

**Student Name**: [Your Name]
**Instructor**: Sir Talal Ahmed
**Course**: React & Tailwind CSS eCommerce Development

## 📄 License

This project is created for educational purposes as part of a React development assignment.

---

*Built with ❤️ using React and Tailwind CSS*