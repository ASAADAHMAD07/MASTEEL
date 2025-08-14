# MA STEEL - Authentication System

## Overview
The MA STEEL billing application now includes a complete login and signup system to secure access to the application.

## Features

### 🔐 Login System
- **Email and Password authentication**
- **Form validation** (required fields, valid email format)
- **Password visibility toggle**
- **"Forgot Password?" link** (redirects to admin contact)
- **"Create Account" link** to signup page
- **Modern, responsive UI** with gradient background
- **Automatic redirect** to homepage after successful login

### 🆕 Signup System
- **Full Name, Email, Password, Confirm Password fields**
- **Comprehensive validation:**
  - All fields required
  - Valid email format
  - Password minimum 8 characters
  - Password strength indicator
  - Password confirmation match
- **Password strength checker** (weak/medium/strong)
- **Password visibility toggles**
- **User storage in localStorage**
- **Automatic redirect** to login page after successful signup

### 🔒 Security Features
- **Authentication check** on all pages
- **Automatic logout** functionality
- **Session management** via localStorage
- **Protected routes** - redirects to login if not authenticated

## File Structure

```
├── login.html          # Login page (default landing page)
├── signup.html         # User registration page
├── index.html          # Main application (protected)
├── redirect.html       # Smart redirect page
├── script.js           # Updated with auth functions
├── styles.css          # Updated with logout button styles
└── README_AUTH.md      # This file
```

## How to Use

### For New Users:
1. **Access the application** - you'll be redirected to `login.html`
2. **Click "Create Account"** to go to the signup page
3. **Fill in your details:**
   - Full Name
   - Email address
   - Password (minimum 8 characters)
   - Confirm Password
4. **Submit the form** - you'll be redirected to login
5. **Login with your credentials**
6. **Access the full application**

### For Existing Users:
1. **Go directly to login page**
2. **Enter your email and password**
3. **Click "Login"**
4. **Access the full application**

### Logout:
- **Click the "Logout" button** in the navigation bar
- **You'll be redirected** to the login page

## Technical Implementation

### Authentication Flow:
1. **User visits any page** → Check authentication status
2. **If not logged in** → Redirect to `login.html`
3. **If logged in** → Allow access to protected pages
4. **Logout** → Clear session and redirect to login

### Data Storage:
- **User credentials** stored in `localStorage.users`
- **Login status** stored in `localStorage.isLoggedIn`
- **Current user data** stored in `localStorage.currentUser`

### Security Notes:
- **Client-side authentication** for demo purposes
- **localStorage** used for data persistence
- **No server-side validation** in this implementation
- **Suitable for development/testing** environments

## Default Landing Page
The login page (`login.html`) is now the default landing page. Users must authenticate before accessing the main application.

## Responsive Design
Both login and signup pages are fully responsive and work on:
- Desktop computers
- Tablets
- Mobile phones

## Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge

## Future Enhancements
- Server-side authentication
- Password hashing
- Email verification
- Password reset functionality
- Remember me feature
- Multi-factor authentication

