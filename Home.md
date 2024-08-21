# Welcome to the BetterMe - Habit Tracker App Wiki!

This project is designed to help users build and maintain positive habits by tracking their progress over time. This Wiki will provide you with all the necessary information about the project, including an overview, detailed documentation of the project's structure, installation instructions, and much more.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Project Structure](#project-structure)
3. [Installation](#installation)
4. [Usage](#usage)
5. [Contributing](#contributing)
6. [Version Changelog](#version-changelog)

---

## Project Overview

**BetterMe** is a habit tracker app for Android that helps users build and maintain positive habits. The app allows users to set personal goals, monitor daily activities, and visualize their progress through charts and calendars. The app aims to make habit tracking simple and effective, keeping users motivated to achieve their goals.

### Key Features
- Add, edit, and delete habits
- Set daily reminders
- Track habit completion with visual progress indicators
- Sync data across devices (optional)
- Customizable UI based on user preferences

---

## Project Structure

The **BetterMe** app is organized as follows:

### 1. `manifests`
- **AndroidManifest.xml**: The core file that defines the essential information about the app, such as components and permissions.

### 2. `java/com.example.betterme`
- **database**:
  - `Converters`: Custom type converters for Room database.
  - `Habit`: Data model representing a habit.
  - `HabitDao`: Data Access Object (DAO) for interacting with the Habit database.
  - `HabitDatabase`: Abstract class for Room database setup.
- **repository**:
  - `HabitRepository`: Manages data operations, providing an interface between the data source and the ViewModel.
- **ui**:
  - `CheckInActivity`: Manages user check-in interactions.
  - `DailyChecklistAdapter`: Adapter for displaying daily habit checklists.
  - `DailyChecklistFragment`: Fragment displaying the daily habit checklist.
  - `HomeFragment`: The main home screen fragment displaying habit overviews.
  - `MainActivity`: The main entry point of the app.
  - `ProgressFragment`: Fragment displaying progress charts.
  - `WeekViewAdapter`: Adapter for displaying weekly habit data.
- **viewmodel**:
  - `HabitViewModel`: Provides data to the UI and survives configuration changes.

### 3. `res`
- **drawable**: Contains XML files for custom shapes, gradients, and icons.
- **layout**: Defines the structure of each screen and UI element.
- **menu**: XML files for the navigation menu.
- **values**: Centralized resources for strings, colors, and themes.

### 4. Gradle Scripts
- **build.gradle.kts (Project: BetterMe)**: Defines project-level configurations.
- **build.gradle.kts (Module: app)**: Defines module-specific build configurations, dependencies, and plugins.
- **gradle.properties**, **settings.gradle.kts**: Project settings and environment configurations.

---

## Installation

To get started with the **BetterMe** app, follow the steps below:

1. **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/betterme.git
    ```
   
2. **Open the project in Android Studio:**
   - Open Android Studio.
   - Select "Open an existing project" and navigate to the cloned repository.

3. **Build the project:**
   - Sync the Gradle files if required.
   - Build the project using Android Studio.

4. **Run the app:**
   - Connect an Android device or use an emulator.
   - Run the project on your device.

---

## Usage

The **BetterMe** app is designed to be user-friendly, with an intuitive interface and simple navigation. Once installed:

1. **Create a Habit:**
   - Open the app and navigate to the home screen.
   - Tap the "Add Habit" button to create a new habit.
   - Set your habit's name, frequency, and reminder settings.

2. **Track Habit Completion:**
   - Use the checklist to mark habits as complete.
   - Visualize your progress with charts and calendars in the progress screen.

3. **Edit or Delete Habits:**
   - Tap on a habit to view details, then edit or delete as needed.

4. **Custom Notifications:**
   - Set up daily notifications to remind yourself to complete your habits.

---

## Contributing

We welcome contributions to the **BetterMe** project! To contribute:

1. **Fork the repository:**
   - Click the "Fork" button at the top right of this repository's GitHub page.

2. **Create a new branch:**
   - Create a new branch for your feature or bugfix.
     ```bash
     git checkout -b feature-name
     ```

3. **Make your changes and commit:**
   - Make sure your code follows the project's coding standards.
   - Write clear commit messages.

4. **Submit a pull request:**
   - Push your branch to your forked repository.
   - Open a pull request against the main branch of this repository.

---

## Version Changelog

### Version 1.0 - Initial Outline Submission (Week 2)
- Project Description: Initial project idea and outline.
- Problem Addressing: Defined the problem that the app aims to solve.
- Platform: Chose Android as the platform for development.
- Front/Back End Support: Listed technologies to be used.
- Functionality: Outlined basic features.
- Design: Created initial wireframes.

### Version 1.1 - Update Submission 1 (Week 4)
- Functionality: Added cloud storage (Firebase) as an optional feature for data synchronization.
- Back End: Included WorkManager for more flexible background task management.
- Design: Refined wireframes based on user feedback, improving layout and navigation flow.

### Version 1.2 - Update Submission 2 (Week 6)
- Front End: Began integrating MPAndroidChart for enhanced visual progress tracking.
- Functionality: Expanded the reminder feature to allow for custom notifications.
- UI/UX Design: Introduced a new theme and color scheme.

### Version 1.3 - Update Submission 3 (Week 8)
- Back End: Improved local data storage efficiency by optimizing Room database queries.
- Functionality: Implemented a streaks feature to motivate users.
- UI Enhancements: Added animations for better engagement.

### Future Updates
- **Version 1.4:** Plan to add social sharing features.
- **Version 1.5:** Introduce a habit template library.
- **Version 1.6:** Enhance accessibility features.
