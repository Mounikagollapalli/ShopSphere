# ShopSphere – Smart E-Commerce Platform

ShopSphere is a responsive e-commerce demo built with React and Vite. It includes a customer storefront for browsing and managing shopping activity, along with an admin dashboard for managing the store.

## Features

### Customer storefront
- Browse the product catalogue.
- Search and filter products.
- Add and remove products from the shopping cart.
- Save products to a wishlist.
- Place and view orders.

### Admin dashboard
- Manage product inventory.
- View and manage customer orders.
- Review sales and store analytics through dashboard charts.

## Tech stack

- **Frontend:** React 19, JavaScript, Vite
- **Styling:** Tailwind CSS
- **Routing:** React Router
- **HTTP client:** Axios
- **Charts:** Recharts
- **Icons:** Lucide React
- **Development tools:** ESLint

## Getting started

### Prerequisites
- Node.js
- npm

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Mounikagollapalli/ShopSphere.git
   ```

2. Open the project folder:

   ```bash
   cd ShopSphere
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed in the terminal.

### Build for production

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## Data and application scope

- The current version does not include Login or Sign Up pages.
- Cart, wishlist, and other demo application data are stored in the browser; data is local to that browser.
- Razorpay checkout, test credentials, and payment-verification serverless functions are not part of the current version.
- No Render service or separate payment backend is required for the current demo.

## Deployment

ShopSphere is a Vite frontend application and can be deployed to **Vercel** by importing this GitHub repository.

Use the default Vite build settings:
- **Build command:** `npm run build`
- **Output directory:** `dist`

---

This project is built for learning and portfolio demonstration. It is not intended to process real customer transactions.
