# AveFold – Developer Profile Management

A modern, responsive developer profile management web application built using HTML, CSS, and JavaScript. The application allows users to create, customize, manage, and download multiple developer profiles through an interactive interface with a frosted-glass design.

## 📸 Project Preview

<!-- Add your project screenshots here after uploading them to GitHub. -->

## ✨ Features

### 1. Profile Management
- Create and manage up to 5 individual developer profiles.
- Edit existing profiles without affecting other profiles.
- Delete profiles with a confirmation dialog to prevent accidental deletion.
- Each profile maintains its own independent information.
- Preloaded default profile displayed on the first visit.

### 2. Custom Profile Sections
- Add multiple custom sections to individual profiles.
- Customize section headings and content.
- Edit default profile information and existing custom sections.
- Save changes or cancel editing.
- Default sections remain available and cannot be accidentally deleted.
- Custom sections are saved independently for each profile.

### 3. Light and Dark Mode
- Functional light and dark theme toggle.
- Smooth transitions when switching themes.
- Theme preference is remembered between browser sessions.

### 4. PDF Download
- Download individual profile cards as PDF files.
- Each PDF contains the selected profile's information.
- Includes professional details, technical skills, default sections, and custom sections.
- Profiles can be downloaded independently without affecting other profiles.
- Dedicated download icon on each profile card.
- Download icon appears on hover with a "Download as PDF" tooltip.
- Download control remains accessible on touch devices.

### 5. Modern UI and Design
- Frosted-glass (glassmorphism) visual design.
- Clean and modern profile card layout.
- Smooth card animations and transitions.
- Hover elevation effects.
- Animated modal interactions.
- Smooth button press effects.
- Profile cards adapt naturally to their content and custom section count.
- Responsive layout for desktop, tablet, and mobile devices.

### 6. Data Persistence
- Browser localStorage is used to save profile information.
- Profiles and custom sections remain available after refreshing the page.
- Each profile's data is stored independently.
- Theme preference persists across sessions.

### 7. Responsive Experience
- Optimized layout for different screen sizes.
- Flexible profile card heights based on content.
- Mobile-friendly controls and interactions.
- Accessible interactions for devices without hover support.
- Reduced-motion accessibility support.

## 🛠️ Technologies Used

- **HTML5** – Application structure.
- **CSS3** – Styling, responsive layouts, glassmorphism, and animations.
- **JavaScript** – Profile management, theme switching, custom sections, and application interactions.
- **localStorage** – Client-side data persistence.
- **PDF generation** – Exporting individual developer profiles as PDF documents.

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari).
- No additional software installation or backend server is required.

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/avefold-assignment.git
   ```

2. Navigate to the project directory:

   ```bash
   cd avefold-assignment
   ```

3. Open `index.html` in your browser.

That's it! The application runs directly in your browser.

## 📂 Project Structure

```text
avefold-assignment/
│
├── index.html
└── README.md
```

*Additional files or folders can be included if the project uses them.*

## 💾 Data Storage

The application uses browser localStorage to persist profile information and theme preferences.

- Data is stored locally in the browser.
- No account registration is required.
- Profiles remain saved after refreshing the page.
- Data is browser-specific and is not automatically synchronized across different devices.

## 🔒 Privacy

Profile information is stored locally in the browser. The application does not require a user account or a backend database.

## 👨‍💻 Author

**Romanch Raj Upadhayay**

---

Built as part of the AveFold Software Engineer practical assignment.