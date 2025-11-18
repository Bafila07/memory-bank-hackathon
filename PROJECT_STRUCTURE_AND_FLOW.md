# Project Structure & Flow Documentation

## Overview
This document describes the structure, purpose, and flow of the "Memory Bank for Alzheimer" project. It covers every file, its role, and the main logic for authentication, face recognition, and reminders.

---

## 1. Project Structure

```
alzeihmer-project/
├── public/
│   └── models/              # Face recognition AI models (TinyFaceDetector, FaceLandmark68, FaceRecognition)
├── src/
│   ├── components/          # React UI components
│   ├── contexts/            # React Contexts for Auth and Memory
│   ├── lib/                 # Supabase client setup
│   └── types/               # TypeScript types
├── supabase/
│   ├── migration/           # SQL migration scripts for DB setup
├── download-models.ps1      # Script to download face-api.js models
├── README.md                # Project documentation
└── ... (config files)
```

---

## 2. File-by-File Description

### Root Files
- **README.md**: Main project documentation and setup instructions.
- **download-models.ps1**: PowerShell script to download all required face-api.js models into `public/models`.
- **package.json / package-lock.json**: Node.js dependencies and scripts.
- **vite.config.ts, tailwind.config.js, tsconfig*.json, eslint.config.js, postcss.config.cjs**: Build, lint, and styling configs.

### `public/models/`
- **face_landmark_68/**, **face_recognition/**, **tiny_face_detector/**: Contain model weights and manifests for face-api.js. Used for face detection and recognition in the browser.

### `src/`
#### Components
- **App.tsx**: Main entry point. Shows either the AuthForm (login/signup) or Dashboard (after login).
- **components/AuthForm.tsx**: Handles login and signup forms, including inline face capture for signup and face login modal.
- **components/InlineFaceCapture.tsx**: Embedded camera component for capturing face descriptor during signup.
- **components/FaceRecognitionLogin.tsx**: Modal for face login. Loads models, starts camera, and detects face for authentication.
- **components/AddMemoryModal.tsx**: Modal to add a new memory (title, description, photo).
- **components/MemoryList.tsx**: Displays list of saved memories.
- **components/AddReminderModal.tsx**: Modal to add a new reminder.
- **components/ReminderList.tsx**: Displays list of reminders.
- **components/Dashboard.tsx**: Main dashboard after login. Shows memories, reminders, analytics.
- **components/Analytics.tsx**: Visualizes memory and reminder stats.

#### Contexts
- **contexts/AuthContext.tsx**: Handles authentication, signup, login, face login, and user state. Manages Supabase auth and profile loading. Implements face descriptor save and match logic.
- **contexts/MemoryContext.tsx**: Manages memory and reminder data, CRUD operations for both.

#### Lib
- **lib/supabase.ts**: Exports a configured Supabase client using environment variables.

#### Types
- **types/index.ts**: TypeScript interfaces and types for user, memory, reminder, etc.

### `supabase/migration/`
- **create_profiles_table.sql**: SQL to create the `profiles` table.
- **add_email_to_profiles.sql**: Adds `email` and `face_login_password` columns to `profiles`.
- **add_face_descriptor.sql**: Adds `face_descriptor` column to `profiles`.
- **add_face_login_token.sql**: (Optional) For advanced face login flows.
- **auto_confirm_and_create_profile.sql**: Sets up trigger/function to auto-confirm users and create profiles on signup.
- **create_reminders_table.sql**: Creates the `reminders` table.
- **fix_profiles_rls.sql**: Fixes row-level security for profiles table.

---

## 3. Project Flow

### Signup
1. User fills in name, role, email, password, and captures face.
2. `AuthContext.signup()` creates a Supabase auth user (auto-confirmed by trigger).
3. Trigger creates a profile in `profiles` table.
4. Face descriptor and password are saved to the profile.

### Login (Password)
1. User enters email and password.
2. `AuthContext.login()` authenticates via Supabase.
3. Loads user profile and sets user state.

### Login (Face)
1. User clicks "Login with Face Recognition".
2. `FaceRecognitionLogin` loads models, starts camera, detects face.
3. `AuthContext.loginWithFace()` matches face descriptor to stored profiles.
4. If match found, logs in using stored password (password-free login).

### Memories
- Users can add, view, and delete memories (title, description, photo).
- Data is stored in the `memories` table, linked to user/profile.

### Reminders
- Users can add, view, and delete reminders (title, description, time).
- Data is stored in the `reminders` table, linked to user/profile.

### Analytics
- Dashboard shows stats on memories and reminders for user/caregiver insight.

---

## 4. Key SQL Queries & Migrations

### Create Profiles Table
```sql
CREATE TABLE public.profiles (
  id uuid PRIMARY KEY,
  full_name text,
  role text,
  email text,
  face_descriptor text,
  face_login_password text,
  created_at timestamp with time zone,
  updated_at timestamp with time zone
);
```

### Auto-Confirm & Profile Trigger
```sql
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE auth.users SET email_confirmed_at = COALESCE(email_confirmed_at, NOW()) WHERE id = NEW.id;
  INSERT INTO public.profiles (id, full_name, role, email, created_at, updated_at)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'full_name', 'User'),
    COALESCE(NEW.raw_user_meta_data->>'role', 'patient'),
    NEW.email,
    NOW(),
    NOW()
  )
  ON CONFLICT (id) DO UPDATE SET email = EXCLUDED.email, updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

DROP TRIGGER IF EXISTS on_auth_user_created ON auth.users;
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.handle_new_user();
```

### Add Face Descriptor Column
```sql
ALTER TABLE public.profiles ADD COLUMN IF NOT EXISTS face_descriptor text;
```

### Add Email & Face Login Password Columns
```sql
ALTER TABLE public.profiles ADD COLUMN IF NOT EXISTS email text;
ALTER TABLE public.profiles ADD COLUMN IF NOT EXISTS face_login_password text;
```

---

## 5. How Face Recognition Works
- During signup, a face descriptor (128-float array) is captured and stored in the user's profile.
- During face login, a new descriptor is captured and compared to all stored descriptors using Euclidean distance (threshold 0.6).
- If a match is found, the app logs in the user using the stored password (password-free experience).

---

## 6. Security Notes
- Passwords are stored in the `face_login_password` column for auto-login (for demo/dev only; use secure methods in production).
- Email confirmation is auto-handled for seamless signup.
- Row-level security is enabled on all tables.

---

## 7. Contribution & Further Development
- Add more analytics, notifications, or caregiver features as needed.
- Improve face login security for production.
- See README.md for setup and usage instructions.

---

**End of Documentation**  
