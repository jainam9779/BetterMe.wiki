# Project Structure

The **BetterMe** app is organized into several key components:

### 1. `manifests`
- **AndroidManifest.xml**: Defines essential information about the app, including components and permissions.

### 2. `java/com.example.betterme`
- **database**:
  - `Converters`: Custom type converters for Room database.
  - `Habit`: Data model representing a habit.
  - `HabitDao`: Data Access Object (DAO) for interacting with the Habit database.
  - `HabitDatabase`: Abstract class for Room database setup.

- **repository**:
  - `HabitRepository`: Handles data operations, providing a clean API to the ViewModel.

- **ui**:
  - `CheckInActivity`: Manages user check-in interactions.
  - `DailyChecklistAdapter`: Adapter for displaying the daily habit checklist.
  - `DailyChecklistFragment`: Fragment displaying the daily habit checklist.
  - `HomeFragment`: Main home screen fragment displaying habit overview.
  - `MainActivity`: The main entry point for the app.
  - `ProgressFragment`: Fragment displaying progress charts.
  - `WeekViewAdapter`: Adapter for displaying weekly habit data.

- **viewmodel**:
  - `HabitViewModel`: Provides data to the UI and survives configuration changes.

### 3. `res`
- **drawable**: Contains XML files for custom shapes, gradients, and icons.
- **layout**: Defines the structure of each screen and UI element.
- **menu**: Contains XML for navigation menu items.
- **values**: Centralized resources for strings, colors, and themes.

### 4. Gradle Scripts
- **build.gradle.kts (Project: BetterMe)**: Defines project-level configurations.
- **build.gradle.kts (Module: app)**: Module-specific build configurations, dependencies, and plugins.
- **gradle.properties**, **settings.gradle.kts**: Project settings and environment configurations.

---

[Back to Home](./Home)
