# College Problem Reporting Portal

A modern, anonymous problem reporting system for college students with real-time data synchronization and beautiful glassmorphism UI.

## Features

- **Anonymous Problem Submission**: Students can report issues without revealing their identity
- **Real-time Updates**: Firebase Realtime Database for instant synchronization across users
- **LocalStorage Fallback**: Data persists even when Firebase is unavailable
- **Admin Dashboard**: Comprehensive management interface for administrators
- **Status Tracking**: Track problem status (Pending, In Progress, Resolved)
- **Category Management**: Organize problems by category (Academic, Infrastructure, Hostel/Mess, etc.)
- **Urgency Levels**: Mark problems as Low, Medium, or High priority
- **Recycle Bin**: Soft delete with restore capability
- **User Management**: Main Admin can add/remove admins and manage roles
- **Public Feed**: Searchable and filterable public view of all problems
- **Modern UI**: Glassmorphism design with gradients, shadows, and smooth animations

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **Firebase Realtime Database** - Backend data storage
- **Lucide React** - Icon library

## Getting Started

### Prerequisites

- Node.js 16+ installed
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd college-problem-portal
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open http://localhost:5173 in your browser

### Building for Production

```bash
npm run build
```

The production build will be created in the `dist` directory.

## Firebase Configuration

The application uses Firebase Realtime Database for data persistence. The configuration is already set up in `src/App.jsx`:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyA-MXri1dnsgzle-XUvqhLDzKgCB2iabOM",
  authDomain: "problem-cabf6.firebaseapp.com",
  projectId: "problem-cabf6",
  storageBucket: "problem-cabf6.firebasestorage.app",
  messagingSenderId: "1076735130595",
  appId: "1:1076735130595:web:5719ea3b7889a8397cbed6",
  measurementId: "G-G5NBYE704W",
  databaseURL: "https://problem-cabf6-default-rtdb.asia-southeast1.firebasedatabase.app"
};
```

### Firebase Database Rules

Ensure your Firebase Realtime Database has the following rules for read/write access:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

To set these rules:
1. Go to Firebase Console → Realtime Database → Rules
2. Paste the rules above
3. Click Publish

## Admin Credentials

**Main Admin:**
- Email: nskr090507@gmail.com
- Password: Sravan

The Main Admin can:
- View all problems and statistics
- Update problem status
- Soft delete problems
- Restore deleted problems
- Permanently delete problems
- Add new admins
- Revoke admin access
- Change admin roles

**Standard Admins:**
- Can view and manage active problems
- Can soft delete problems
- Cannot access Recycle Bin or User Management

## Deployment

### Cloudflare Pages

1. **Build the project:**
```bash
npm run build
```

2. **Deploy to Cloudflare Pages:**

   **Option A: Using Cloudflare Dashboard**
   - Log in to Cloudflare Dashboard
   - Go to Workers & Pages → Create Application → Pages
   - Select "Upload Assets"
   - Upload the entire `dist` folder
   - Click "Deploy Site"

   **Option B: Using Wrangler CLI**
   ```bash
   # Install Wrangler
   npm install -g wrangler

   # Login to Cloudflare
   wrangler login

   # Deploy
   wrangler pages deploy dist --project-name=college-problem-portal
   ```

   **Option C: Using Git Integration**
   - Push your code to GitHub/GitLab
   - In Cloudflare Dashboard, connect your Git repository
   - Configure build settings:
     - Build command: `npm run build`
     - Build output directory: `dist`
   - Deploy automatically on push

3. **Custom Domain (Optional):**
   - In Cloudflare Dashboard, go to your Pages project
   - Click "Custom Domains"
   - Add your domain and follow the DNS instructions

### Other Hosting Platforms

The `dist` folder can be deployed to any static hosting service:
- **Netlify**: Drag and drop the `dist` folder to Netlify dashboard
- **Vercel**: `vercel deploy dist`
- **GitHub Pages**: Push `dist` folder to `gh-pages` branch
- **AWS S3 + CloudFront**: Upload `dist` contents to S3 bucket

## Project Structure

```
college-problem-portal/
├── dist/                 # Production build output
├── node_modules/         # Dependencies
├── src/
│   ├── App.jsx          # Main application component
│   ├── main.jsx         # React entry point
│   └── index.css        # Tailwind CSS imports
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind CSS configuration
└── postcss.config.js    # PostCSS configuration
```

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT

## Support

For issues or questions, please contact the development team.
