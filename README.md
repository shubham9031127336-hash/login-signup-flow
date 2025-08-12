# Login & Signup Flow Prototype

A comprehensive, responsive login and signup flow prototype based on the Figma design. This prototype includes both desktop and mobile versions with full functionality and smooth animations.

## 🚀 Features

### Pages Included
- **Desktop Signup Page** - Complete signup form with validation
- **Desktop Login Page** - Login with password and OTP options
- **Login with OTP Page** - 4-digit OTP verification
- **Forgot Password Page** - Password reset flow
- **Create Password Page** - New password creation
- **Mobile Signup Page** - Responsive mobile signup
- **Mobile Login Page** - Mobile login with tabs
- **Mobile Login OTP Page** - Mobile OTP verification

### Key Features
- ✅ **Responsive Design** - Works on desktop and mobile
- ✅ **Form Validation** - Real-time validation with error messages
- ✅ **Password Toggle** - Show/hide password functionality
- ✅ **OTP Input** - Auto-focus and navigation between OTP fields
- ✅ **Social Login** - Google and Facebook integration (UI only)
- ✅ **Smooth Animations** - Fade-in and slide transitions
- ✅ **Loading States** - Button loading animations
- ✅ **Notifications** - Success/error notification system
- ✅ **Keyboard Navigation** - Full keyboard support
- ✅ **Accessibility** - ARIA labels and focus management

## 🎨 Design System

### Colors
- **Primary Orange**: `#F3733D`
- **Dark Blue**: `#2A3568`
- **Light Orange**: `#FFB799`
- **Text Gray**: `#4C4C4A`
- **Light Gray**: `#7F7F7C`
- **Background**: `#FFF6F2`
- **White**: `#FFFFFF`

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 400 (Regular), 500 (Medium), 700 (Bold)

### Components
- **Input Fields**: Rounded with icons and validation states
- **Buttons**: Primary and secondary styles with hover effects
- **Checkboxes**: Custom toggle switches
- **Social Buttons**: Google and Facebook styled buttons
- **OTP Inputs**: Individual digit inputs with auto-focus

## 📱 Responsive Breakpoints

- **Desktop**: 1366px width (default)
- **Mobile**: 390px width (iPhone-like)
- **Tablet**: Responsive scaling between breakpoints

## 🛠️ How to Use

### 1. Open the Prototype
```bash
# Navigate to the project directory
cd login-signup-flow

# Open index.html in your browser
open index.html
```

### 2. Navigation
- **Toggle View**: Use the "Toggle Mobile/Desktop" button in the top-right corner
- **Page Navigation**: Click on links to navigate between pages
- **Form Submission**: Fill out forms and submit to see validation and success states

### 3. Interactive Elements

#### Form Validation
- Try submitting empty forms to see validation errors
- Enter invalid email formats to see email validation
- Test password requirements (minimum 6 characters)
- OTP inputs only accept numbers

#### Password Toggle
- Click the eye icon next to password fields to show/hide passwords

#### OTP Input
- Enter numbers in OTP fields
- Use arrow keys to navigate between fields
- Backspace to go to previous field

#### Social Login
- Click Google or Facebook buttons to see loading states
- Simulated 2-second connection delay

#### Checkboxes
- Toggle checkboxes to see custom switch animations
- Required checkboxes for signup forms

## 🔧 Customization

### Modifying Colors
Edit the `styles.css` variables.

### Adding New Pages
1. Add HTML structure in `index.html`
2. Add CSS in `styles.css`
3. Add JS in `script.js`

## 📁 File Structure
```
login-signup-flow/
├── index.html
├── styles.css
├── script.js
└── README.md
```

## 📄 License
Prototype for demonstration purposes only.
