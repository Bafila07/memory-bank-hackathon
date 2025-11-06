# Memory Bank - Alzheimer's Care Application# React + TypeScript + Vite



A web application designed to help Alzheimer's patients preserve memories and manage daily routines through face recognition technology.This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.



## FeaturesCurrently, two official plugins are available:



### 🎭 Face Recognition Authentication- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh

- **Password-free login** using facial recognition- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

- Face capture during signup for secure authentication

- Auto-login with stored credentials after face match## React Compiler



### 💭 Memory ManagementThe React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

- Add and preserve precious memories

- Store photos, notes, and important moments## Expanding the ESLint configuration

- Easy-to-use interface for patients and caregivers

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

### ⏰ Reminders System

- Set up daily reminders for medications, appointments, etc.```js

- Time-based notificationsexport default defineConfig([

- Simple reminder management  globalIgnores(['dist']),

  {

### 📊 Analytics Dashboard    files: ['**/*.{ts,tsx}'],

- Track memory entries over time    extends: [

- Monitor reminder completion      // Other configs...

- Visual insights for caregivers

      // Remove tseslint.configs.recommended and replace with this

## Tech Stack      tseslint.configs.recommendedTypeChecked,

      // Alternatively, use this for stricter rules

- **Frontend**: React 18 + TypeScript + Vite      tseslint.configs.strictTypeChecked,

- **Styling**: Tailwind CSS      // Optionally, add this for stylistic rules

- **Backend**: Supabase (PostgreSQL + Authentication)      tseslint.configs.stylisticTypeChecked,

- **Face Recognition**: face-api.js

- **AI Models**: TinyFaceDetector, FaceLandmark68, FaceRecognition      // Other configs...

    ],

## Setup Instructions    languageOptions: {

      parserOptions: {

### Prerequisites        project: ['./tsconfig.node.json', './tsconfig.app.json'],

- Node.js (v16 or higher)        tsconfigRootDir: import.meta.dirname,

- npm or yarn      },

- Supabase account      // other options...

    },

### Installation  },

])

1. Clone the repository```

```bash

git clone <your-repo-url>You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

cd alzeihmer-project

``````js

// eslint.config.js

2. Install dependenciesimport reactX from 'eslint-plugin-react-x'

```bashimport reactDom from 'eslint-plugin-react-dom'

npm install

```export default defineConfig([

  globalIgnores(['dist']),

3. Download face recognition models  {

```bash    files: ['**/*.{ts,tsx}'],

.\download-models.ps1    extends: [

```      // Other configs...

      // Enable lint rules for React

4. Set up environment variables      reactX.configs['recommended-typescript'],

Create a `.env` file in the root directory:      // Enable lint rules for React DOM

```env      reactDom.configs.recommended,

VITE_SUPABASE_URL=your_supabase_url    ],

VITE_SUPABASE_ANON_KEY=your_supabase_anon_key    languageOptions: {

```      parserOptions: {

        project: ['./tsconfig.node.json', './tsconfig.app.json'],

5. Run database migrations in Supabase SQL Editor        tsconfigRootDir: import.meta.dirname,

```sql      },

-- Add email and face_login_password columns to profiles      // other options...

ALTER TABLE public.profiles ADD COLUMN IF NOT EXISTS email text;    },

ALTER TABLE public.profiles ADD COLUMN IF NOT EXISTS face_login_password text;  },

])

-- Create trigger to auto-sync email from auth.users```

CREATE OR REPLACE FUNCTION public.sync_email_to_profile()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE public.profiles 
  SET email = NEW.email 
  WHERE id = NEW.id;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

DROP TRIGGER IF EXISTS sync_email_trigger ON auth.users;
CREATE TRIGGER sync_email_trigger
  AFTER INSERT OR UPDATE ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.sync_email_to_profile();
```

6. Start the development server
```bash
npm run dev
```

The app will be available at `http://localhost:5173` (or another port if occupied).

## Usage

### First Time Setup
1. Click "Sign Up"
2. Enter your name, role (Patient/Caregiver), email, and password
3. Allow camera access when prompted
4. Capture your face photo
5. Complete signup

### Login
- **With Password**: Enter email and password
- **With Face**: Click "Login with Face Recognition", allow camera access, and scan your face

### Adding Memories
1. Go to Dashboard
2. Click "Add Memory"
3. Enter title, description, and optionally upload a photo
4. Save

### Setting Reminders
1. Navigate to Reminders section
2. Click "Add Reminder"
3. Set title, description, and time
4. Save

## Project Structure
```
alzeihmer-project/
├── public/
│   └── models/              # Face recognition AI models
├── src/
│   ├── components/          # React components
│   ├── contexts/            # React contexts (Auth, Memory)
│   ├── lib/                 # Supabase client
│   └── types/               # TypeScript types
├── supabase/
│   ├── functions/           # Edge functions
│   └── migration/           # Database migrations
└── README.md
```

## License

MIT

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
