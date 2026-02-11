# SM Sales - Elegant Women's Fashion E-Commerce Website

A beautiful, modern React e-commerce website for ladies' clothing with smooth parallax animations and elegant design.

![SM Sales](https://img.shields.io/badge/React-18.2.0-blue)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-10.16.4-purple)

## ✨ Features

- 🎨 **Elegant Design** - Sophisticated color scheme with gold accents and premium typography
- 🌊 **Parallax Animations** - Smooth scroll-triggered animations inspired by modern web design
- 🛍️ **Full E-Commerce Functionality** - Shopping cart, product filters, size selection
- 📱 **Fully Responsive** - Works beautifully on desktop, tablet, and mobile
- ⚡ **Fast Performance** - Optimized React components with Framer Motion
- 🎭 **4 Main Pages** - Home, Shop, Product Detail, Cart, and About

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Navigate to project folder**
   ```bash
   cd sm-sales-react
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm start
   ```

4. **Open in browser**
   ```
   http://localhost:3000
   ```

## 📁 Project Structure

```
sm-sales-react/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navigation.js      # Navigation bar component
│   │   └── Footer.js          # Footer component
│   ├── pages/
│   │   ├── HomePage.js        # Home page with hero and featured products
│   │   ├── ShopPage.js        # Shop page with product grid and filters
│   │   ├── ProductDetail.js   # Individual product page
│   │   ├── CartPage.js        # Shopping cart page
│   │   └── AboutPage.js       # About us page
│   ├── data/
│   │   └── products.js        # Product inventory data
│   ├── App.js                 # Main app component with routing
│   ├── App.css                # Global styles
│   └── index.js               # Entry point
├── package.json
└── README.md
```

## 🎨 Design Features

### Color Palette
- **Primary**: `#2C1810` (Rich Brown)
- **Secondary**: `#8B4513` (Saddle Brown)
- **Accent**: `#D4AF37` (Gold)
- **Light**: `#F5F1E8` (Cream)
- **Background**: `#FFF8E7` (Warm White)

### Typography
- **Headings**: Playfair Display (Elegant serif)
- **Body**: Montserrat (Clean sans-serif)
- **Accents**: Cormorant Garamond (Sophisticated serif)

### Animations
- Parallax scrolling effects on hero section
- Smooth scroll-triggered animations
- Floating elements with continuous animation
- Hover effects on products
- Page transitions

## 🛠️ Built With

- **React 18.2.0** - Frontend framework
- **Framer Motion 10.16.4** - Animation library
- **CSS3** - Styling with custom properties
- **Google Fonts** - Premium typography

## 📦 Product Inventory

The website includes 12 carefully curated products:

- **Dresses** - Evening gowns, summer dresses, cocktail dresses
- **Tops** - Cashmere cardigans, silk blouses
- **Outerwear** - Blazers, trench coats, leather jackets
- **Bottoms** - Pleated skirts, wide-leg trousers

## 🎯 Key Components

### HomePage
- Hero section with parallax animations
- Floating product elements (like the food images in the reference video)
- Featured products grid
- Customer testimonials
- Newsletter signup

### ShopPage
- Product filtering by category
- Responsive product grid
- Smooth animations on scroll
- Quick view functionality

### ProductDetail
- Large product images
- Size selection
- Add to cart functionality
- Detailed product information

### CartPage
- Item quantity controls
- Remove items
- Price calculation
- Free shipping threshold indicator

## 🎨 Customization

### Changing Colors
Edit the CSS variables in `src/App.css`:

```css
:root {
  --primary: #2C1810;
  --secondary: #8B4513;
  --accent: #D4AF37;
  /* etc. */
}
```

### Adding Products
Edit `src/data/products.js`:

```javascript
{
  id: 13,
  name: 'Your Product Name',
  category: 'Category',
  price: 199.99,
  image: 'image-url',
  description: 'Description',
  sizes: ['XS', 'S', 'M', 'L', 'XL']
}
```

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build/` folder.

### Deploy Options

- **Vercel**: `vercel --prod`
- **Netlify**: Drag and drop `build/` folder
- **GitHub Pages**: Use `gh-pages` package

## 📄 License

This project is open source and available for personal and commercial use.

## 👏 Credits

- **Design Inspiration**: Modern e-commerce websites with parallax effects
- **Animation Concept**: Inspired by food website scroll animations
- **Fonts**: Google Fonts (Playfair Display, Cormorant Garamond, Montserrat)

## 💡 Future Enhancements

- [ ] Backend integration for real product data
- [ ] User authentication
- [ ] Payment gateway integration
- [ ] Wishlist functionality
- [ ] Product reviews and ratings
- [ ] Advanced filtering (price range, color, etc.)
- [ ] Search functionality

## 🤝 Contributing

Feel free to fork this project and customize it for your own needs!

## 📞 Support

For questions or issues, please open an issue in the repository.

---

**Built with ❤️ for SM Sales**

Enjoy your beautiful new e-commerce website! 🎉
