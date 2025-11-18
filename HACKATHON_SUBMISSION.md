# Hackathon Submission: Memory Bank for Alzheimer

## Problem Statement

Alzheimer's patients and their caregivers face significant challenges in preserving precious memories, managing daily routines, and ensuring medication adherence. As memory loss progresses, patients struggle to recall important events, recognize loved ones, and maintain independence. Caregivers need tools to support patients, reduce stress, and improve quality of life.

## Solution Overview

**Memory Bank for Alzheimer** is a web application designed to help Alzheimer's patients and caregivers:
- **Preserve and relive memories** with photos, videos, audio, and notes
- **Authenticate securely and easily** using password-free face recognition
- **Set and manage reminders** for medications, appointments, and daily tasks
- **Track analytics** for memory and reminder usage

## Key Features

- **Face Recognition Authentication**: Users can sign up and log in using their face, making access easy for patients who may forget passwords.
- **Memory Management**: Add, view, and organize memories with media and emotional tags.
- **Reminders System**: Schedule reminders for important tasks and medications.
- **Analytics Dashboard**: Visualize memory and reminder activity for patients and caregivers.
- **Secure, Scalable Backend**: Built on Supabase (PostgreSQL, Auth, Storage) with row-level security.

## Technical Implementation

### Frontend
- **React 18 + TypeScript**: Modern, maintainable UI
- **Tailwind CSS**: Fast, responsive styling
- **face-api.js**: In-browser face detection and recognition
- **Vite**: Fast development/build tooling

### Backend
- **Supabase**: Managed PostgreSQL, Auth, and Storage
- **Database Schema**:
  - `profiles`: User info, face descriptor, email, etc.
  - `memories`: Memories with media URLs, tags, emotion, etc.
  - `reminders`: Reminders for tasks/medications
- **Storage**: Media files (images, audio, video) stored in Supabase Storage, URLs saved in DB
- **Auth**: Email/password and face login (password-free)
- **Triggers**: Auto-create profile and auto-confirm email on signup

### Face Recognition Flow
- During signup, user captures face; descriptor is stored in profile
- During login, user scans face; descriptor is compared to all profiles
- If match (Euclidean distance < 0.6), user is auto-logged in

### Media Handling
- Files are uploaded to Supabase Storage
- Public URLs are saved in the `memories` table
- Media is displayed in the app using these URLs

### Security
- Row-level security on all tables
- Passwords for face login are stored only for demo/dev (not production)
- Email confirmation is automated for seamless onboarding

## Project Flow
1. **Sign Up**: Enter details, capture face, create profile
2. **Login**: Use password or face recognition
3. **Add Memories**: Upload media, tag emotions, save notes
4. **Set Reminders**: Schedule and manage daily tasks
5. **Dashboard**: View analytics and manage content

## Impact
- **For Patients**: Easy, secure access; memory preservation; routine management
- **For Caregivers**: Insight into patient activity; reduced stress; better support

## Technologies Used
- React, TypeScript, Tailwind CSS, Vite
- Supabase (PostgreSQL, Auth, Storage)
- face-api.js (AI models for face recognition)

## Further Improvements
- Mobile app version
- Caregiver-patient chat
- Advanced analytics and notifications
- More secure face login (token-based)

## Team & Contributors
- [Your Name(s) Here]

---

**Thank you for considering our project!**
