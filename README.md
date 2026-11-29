# RoamHaven 🌍✈️

[![Node.js](https://img.shields.io/badge/Node.js-v24.20.0-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-v5.3.0-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-v9.11-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Media_API-3448C5?logo=cloudinary&logoColor=white)](https://cloudinary.com/)
[![Mapbox](https://img.shields.io/badge/Mapbox_GL-v3.0.1-000000?logo=mapbox&logoColor=white)](https://www.mapbox.com/)
[![Render](https://img.shields.io/badge/Render-Deployed_Live-46E3B7?logo=render&logoColor=white)](https://roamhaven-w7sd.onrender.com/Listings)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](https://opensource.org/licenses/ISC)

> **"The freedom to roam the world, with the comfort of a haven to call home."**

**RoamHaven** is a production-grade full-stack vacation rental and travel discovery platform engineered from the ground up. Built with Node.js, Express 5, MongoDB Atlas, and modern ES Modules, it features real-time search, category filtering, a dynamic multi-tier taxation engine, server-side pagination, interactive geospatial mapping with Mapbox, a 6-color accent theme switcher with zero-flicker light/dark mode, and role-based access control.

🌐 **Live Application:** [https://roamhaven-w7sd.onrender.com/Listings](https://roamhaven-w7sd.onrender.com/Listings)  
💻 **GitHub Repository:** [https://github.com/bharadwajgadepalli02/RoamHaven](https://github.com/bharadwajgadepalli02/RoamHaven)

---

## 🚀 Key Engineering Highlights

### 1. 🎨 Dynamic Theme Engine & Zero-Flicker Light/Dark Mode
- **6 Accent Colors**: Ocean Blue (`#0d6efd`), Emerald Green (`#059669`), Sunset Coral (`#fe424d`), Royal Violet (`#7c3aed`), Amber Gold (`#f59e0b`), and Rose Pink (`#ec4899`).
- **Zero-Flicker Hydration**: Utilizes an immediate-execution script in `<head>` to read preferences from `localStorage` before the DOM renders, preventing Flash of Unstyled Content (FOUC).
- **CSS Custom Properties**: Full UI adaptability across cards, navbars, forms, and accordions via `:root` and `[data-bs-theme="dark"]`.

### 2. 💰 Real-World Multi-Tier Tax Engine
- Replaced flat tax rates with real-world **per-listing GST brackets (5%, 12%, 18%, 28%)**.
- **Live Price Preview**: Instant calculation preview on creation and editing forms based on user inputs.
- **Persistent Toggle Switch**: Global tax toggle remembers user preferences across page navigation via `localStorage`.

### 3. 🗺️ Geospatial Intelligence with Mapbox GL JS
- Integrated forward geocoding via `@mapbox/mapbox-sdk` to convert locations into GeoJSON `Point` coordinates `[longitude, latitude]`.
- Interactive Mapbox maps render on listing detail pages with markers dynamically synchronized to match the active accent palette.

### 4. ☁️ Cloud Media Storage with Transactional Rollbacks
- Multi-part media handling powered by **Multer** and **Cloudinary** (`multer-storage-cloudinary`).
- **Rollback Safeguards**: Automatically deletes newly uploaded images from Cloudinary if listing creation, database persistence, or Joi schema validation fails, preventing cloud storage leaks.
- Replaces old images upon updates and purges associated media upon listing deletion.

### 5. ⭐ Accessible Star Rating (`starability-slot`)
- Implements accessible pure-CSS star rating animations based on [LunarLogic/starability](https://github.com/LunarLogic/starability).
- Features slot-machine keyframe roll transitions (`@keyframes star-slot`) with guaranteed neutral unrated states prior to selection.

### 6. 🛡️ Enterprise Security & Session Clustering
- **Clustered Session Store**: Sessions persisted in MongoDB Atlas using `connect-mongo` with a 24-hour touch throttle.
- **Reverse-Proxy Compliance**: Configured `app.set("trust proxy", 1)` and secure HTTPS cookies for production cloud hosting.
- **Authentication**: Salted PBKDF2 password hashing and session management with **Passport.js**.
- **Two-Tier Validation**: Client-side Bootstrap feedback paired with server-side schema verification powered by **Joi**.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Runtime** | Node.js (v24 ES Modules), Express.js (v5.3) |
| **Database & ODM** | MongoDB Atlas, Mongoose (v9.11) |
| **Cloud Hosting** | Render (Web Service), Cloudinary API (Media Storage) |
| **Geospatial & Maps** | Mapbox GL JS (v3.0), Mapbox Geocoding SDK |
| **Authentication** | Passport.js, Passport-Local, Passport-Local-Mongoose |
| **Session Management**| Express-Session, Connect-Mongo |
| **Templating & UI** | EJS, EJS-Mate, Bootstrap 5, FontAwesome 6 |
| **Validation** | Joi Schema Validator |

---

## 📁 Project Architecture

```text
RoamHaven/
├── models/
│   ├── data.js               # Enriched 33-item sample dataset with categories & coordinates
│   ├── listing.js            # Mongoose Schema with category enum & GeoJSON geometry
│   ├── review.js             # Mongoose Schema for reviews (1-5 star validation)
│   └── user.js               # Mongoose Schema for Passport authentication
├── public/
│   ├── css/
│   │   ├── rating.css        # Starability slot pure CSS animation
│   │   └── style.css         # Dark/light theme properties, palette accents & layout
│   └── js/
│       ├── formValidation.js # Bootstrap client-side form validation
│       ├── map.js            # Mapbox map initializer & theme-synchronized marker
│       ├── priceTax.js       # Live listing form tax calculator preview
│       ├── taxToggle.js      # Global tax switch with localStorage persistence
│       └── theme.js          # Zero-flicker theme engine (6 colors + dark mode)
├── routes/
│   ├── listingRoute.js       # RESTful router.route() for listing CRUD & pagination
│   ├── reviewRoue.js         # RESTful router.route() for review CRUD
│   └── userRoute.js          # RESTful router.route() for user auth (/signup, /login, /logout)
├── utils/
│   ├── ExpressError.js       # Centralized error class
│   └── wrapAsync.js          # Async route wrapper for exception handling
├── views/
│   ├── includes/
│   │   ├── flashMessages.ejs # Dismissible Bootstrap flash banners
│   │   ├── footer.ejs        # Footer with profile links & brand copyright
│   │   └── navbar.ejs        # Navigation bar, search input & theme dropdown
│   ├── layouts/
│   │   └── boilerplate.ejs   # Base layout with SVG compass favicon & theme pre-hydration
│   ├── Listings/
│   │   ├── create.ejs        # Listing creation & edit form with live tax calculator
│   │   ├── error.ejs         # Centralized error page
│   │   ├── index.ejs         # Listings grid, category filter strip & 5-way pagination
│   │   └── show.ejs          # Listing details, aligned action buttons & Mapbox map
│   ├── Users/
│   │   ├── login.ejs         # Login form
│   │   └── signup.ejs        # Registration form
│   └── help.ejs              # Platform user guide & FAQ
├── cloudConfig.js            # Cloudinary storage bridge & upload configuration
├── init_db.js                # Database seeder script
├── middleware.js             # Auth middleware (isLoggedIn, isOwner, Joi validation)
├── schema.js                 # Joi server-side validation schemas
├── app.js                    # Express app initialization, sessions & routing
├── package.json              # Project dependencies & scripts
└── README.md                 # Project documentation
```

---

## 🌐 RESTful API Endpoints

### 🏡 Listings (`/Listings`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/Listings` | Public | Paginated listings with search (`?search=`), category filter (`?category=`), and page index |
| `POST` | `/Listings` | Logged In | Upload image to Cloudinary, geocode coordinates, and create listing |
| `GET` | `/Listings/new` | Logged In | Render listing creation form |
| `GET` | `/Listings/:id` | Public | Render detail view with Mapbox map and reviews |
| `PATCH` | `/Listings/:id` | Owner Only | Update listing details, replace Cloudinary image, and re-geocode coordinates |
| `DELETE` | `/Listings/:id` | Owner Only | Delete listing, remove Cloudinary image, and cascade delete reviews |
| `GET` | `/Listings/:id/edit` | Owner Only | Render listing edit form |

### ⭐ Reviews (`/Listings/:id/reviews`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/Listings/:id/reviews` | Logged In | Submit a new rating (1–5 stars) and review comment |
| `DELETE` | `/Listings/:id/reviews/:reviewId` | Author Only | Delete review and remove reference from listing |

### 🔐 Authentication (`/`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/signup` | Public | Render registration form |
| `POST` | `/signup` | Public | Register new user account and log in |
| `GET` | `/login` | Public | Render login form |
| `POST` | `/login` | Public | Authenticate user and initialize session |
| `GET` | `/logout` | Logged In | Destroy user session and redirect |

---

## ⚙️ Installation & Local Setup

### 1. Clone Repository
```bash
git clone https://github.com/bharadwajgadepalli02/RoamHaven.git
cd RoamHaven
npm install
```

### 2. Environment Configuration
Create a `.env` file in the root directory:
```env
PORT=8080
ATLASDB_URL=mongodb+srv://<username>:<password>@cluster0.xyz.mongodb.net/roamhaven?retryWrites=true&w=majority
SECRET=your_super_secret_session_key
MAP_TOKEN=your_mapbox_public_token
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
```

### 3. Seed Database
Populate your MongoDB database with the enriched 33-item dataset:
```bash
node init_db.js
```

### 4. Start Application
```bash
node app.js
```
Open [http://localhost:8080](http://localhost:8080) in your browser.

---

## 🚀 Deployment Guide (Render)

1. Connect your repository to **[Render](https://render.com/)**.
2. Create a **New Web Service**:
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node app.js`
3. Under **Environment Variables**, add:
   - `NODE_ENV` = `production`
   - `PORT` = `8080`
   - `ATLASDB_URL` = `<your-mongodb-atlas-uri>`
   - `SECRET` = `<your-session-secret>`
   - `MAP_TOKEN` = `<your-mapbox-token>`
   - `CLOUD_NAME` = `<your-cloudinary-name>`
   - `CLOUD_API_KEY` = `<your-cloudinary-key>`
   - `CLOUD_API_SECRET` = `<your-cloudinary-secret>`
4. Deploy the service to get your live platform link.

---

## 👤 Author

**Bharadwaj Gadepalli**
- **GitHub:** [@bharadwajgadepalli02](https://github.com/bharadwajgadepalli02)
- **LinkedIn:** [Bharadwaj Gadepalli](https://www.linkedin.com/in/bharadwaj-gadepalli-0ab474245/)
