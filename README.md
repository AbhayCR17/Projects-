# EduFinder - College Discovery Platform

A comprehensive web application for students and parents to find information about engineering and management universities in India and abroad.

## Features

### 🎓 College Search & Discovery
- Browse colleges with detailed information
- Filter by:
  - Region (India, USA, UK, Canada, Australia, etc.)
  - College type (Engineering, Management, Both)
  - Fee constraints
  - Ranking
  - Entrance exam requirements
- Search by college name or location

### 📊 Comprehensive College Information
Each college listing includes:
- Tuition and housing prices
- Eligibility requirements
- Campus placement options
- Housing facilities
- Scholarship schemes
- Campus support services
- Rules and regulations
- Available courses

### 🧠 Aptitude Test
Comprehensive aptitude test with three sections:
- **Verbal Section**: Tests language skills, vocabulary, grammar
- **Quantitative Section**: Tests mathematical and problem-solving abilities
- **General Knowledge Section**: Tests awareness and general knowledge

The test consists of 30 multiple-choice questions (10 per section) and provides detailed results with recommendations.

### 🎯 Career Guidance
- Personalized recommendations based on aptitude test results
- Career path suggestions
- College recommendations based on performance
- Tips for choosing the right college

### 👤 User Authentication
- User registration with qualifications tracking
- Secure login/logout
- User profile management
- Test results saved to user account

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Firebase
  - Firebase Authentication (Email/Password)
  - Cloud Firestore (Database)
- **Icons**: Font Awesome 6.4.0

## Project Structure

```
PRO-1/
├── index.html              # Landing page
├── login.html              # User login page
├── register.html           # User registration page
├── colleges.html           # College search and browse
├── college-detail.html     # Individual college details
├── aptitude-test.html      # Aptitude test interface
├── career-guidance.html    # Career guidance and recommendations
├── css/
│   └── style.css          # Main stylesheet
├── js/
│   ├── app.js             # General app functionality
│   ├── firebase-config.js # Firebase configuration
│   ├── auth.js            # Authentication logic
│   ├── colleges.js        # College search and filtering
│   └── aptitude-test.js   # Aptitude test logic
└── README.md              # This file
```

## Setup Instructions

### 1. Firebase Configuration

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Authentication:
   - Go to Authentication > Sign-in method
   - Enable Email/Password authentication
3. Create Firestore Database:
   - Go to Firestore Database
   - Create database in production mode
   - Set up security rules (for development, you can use test mode)
4. Get your Firebase configuration:
   - Go to Project Settings > General
   - Scroll down to "Your apps" and add a web app
   - Copy the Firebase configuration object

### 2. Update Firebase Config

Open `js/firebase-config.js` and replace the placeholder values with your Firebase configuration:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_STORAGE_BUCKET",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

### 3. Firestore Collections

The app uses the following Firestore collections:
- `users` - User profiles and information
- `colleges` - College data and details
- `testResults` - Aptitude test results

The app will automatically initialize sample college data on first run.

### 4. Run the Application

1. Open `index.html` in a web browser
2. Or use a local development server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   ```
3. Navigate to `http://localhost:8000` in your browser

## Usage

1. **Browse Colleges**: Navigate to the Colleges page to search and filter colleges
2. **View Details**: Click on any college card to see comprehensive details
3. **Take Aptitude Test**: Complete the aptitude test to get personalized recommendations
4. **Get Career Guidance**: View career guidance based on your test results
5. **Register/Login**: Create an account to save your test results and preferences

## Features in Detail

### College Filtering
- Search by name or location
- Filter by region (India, USA, UK, etc.)
- Filter by college type
- Set maximum fee constraints
- Filter by minimum ranking
- Filter by entrance exam type

### Aptitude Test
- 30 questions total (10 per section)
- Real-time progress tracking
- Instant results with detailed breakdown
- Section-wise performance analysis
- Personalized recommendations

### Career Guidance
- Recommendations based on test performance
- Career path suggestions
- College recommendations
- Tips for college selection

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Future Enhancements

- [ ] Add more colleges to the database
- [ ] Implement advanced filtering options
- [ ] Add comparison feature for colleges
- [ ] Implement saved favorites
- [ ] Add user reviews and ratings
- [ ] Integration with college application portals
- [ ] Mobile app version

## License

This project is created for educational purposes.

## Support

For issues or questions, please contact the development team.

---

**Note**: Remember to configure your Firebase project before using the application. The app includes sample data that will work even without Firebase, but full functionality requires proper Firebase setup.

