# COUNTRY CURRENCY MANAGEMENT APPLICATION USING ANDROID STUDIO

**Name:** Vikaash P

## Software Requirements

- Android Studio
- Android SDK
- Android Virtual Device (AVD)
- Java
- XML
- SQLite Database

---

## Step 1 – System Requirements

The required software tools are used to develop, design, and run Android applications. Android Studio provides the development environment, Java is used to implement application functionality, XML is used to design the user interface, and SQLite is used for local database management.

### Required Software

- Android Studio
- Java Development Kit (JDK)
- Android SDK
- Android Emulator

---

## Step 2 – Setup Android Studio

Android Studio is the official Integrated Development Environment (IDE) used for Android application development.

### Installation Procedure

1. Download and install Android Studio.
2. Install the required Android SDK components.
3. Configure the Android SDK location.
4. Set up an Android Virtual Device if required.
5. Launch Android Studio.
6. Create a new Android project using the Empty Views Activity template.
7. Select Java as the programming language.

---

## Creating the Country Currency Management Application

1. Create the Android project named `CountryCurrencyApp`.
2. Create the `DatabaseHelper.java` class to create and manage the SQLite database.
3. Create the `DBManager.java` class to perform database operations.
4. Create the `CountryListActivity.java` class to display all countries and currencies using a ListView.
5. Create the `AddCountryActivity.java` class to add new country and currency records.
6. Create the `ModifyCountryActivity.java` class to update and delete existing records.
7. Design the required XML layouts for listing, adding, and modifying country details.
8. Initialize the required EditText, Button, and ListView components.
9. Implement button click events using appropriate listeners.
10. Implement the functionality to insert country and currency details.
11. Display the stored records in the ListView.
12. Implement update and delete operations.
13. Store all records using the SQLite database.
14. Validate input fields to prevent empty entries.

---

## Step 3 – Create Android Virtual Device (AVD)

An Android Virtual Device is used to test and run the application without requiring a physical Android phone.

### Procedure

1. Open Device Manager in Android Studio.
2. Click Create Virtual Device.
3. Select a suitable device configuration.
4. Select and download an Android system image if required.
5. Finish the configuration and start the emulator.
6. Select the emulator from the device dropdown menu.

---

## Step 4 – Run the Application

Open the Country Currency Management project in Android Studio. Select the configured Android Emulator and click the Run button. Wait for the application to build and launch.

Test the application by adding country names and their corresponding currencies. Verify that the records are displayed correctly in the ListView. Test the update and delete functionalities to ensure that database records are modified and removed successfully.

---

## Output

### 1. Country List Screen

**Screenshot:**

<!-- Insert country list screenshot here -->

![Country List Screen](screenshots/country-list.png)

### 2. Add Country Screen

**Screenshot:**

<!-- Insert add country screenshot here -->

![Add Country Screen](screenshots/add-country.png)

### 3. Modify Country Screen

**Screenshot:**

<!-- Insert modify country screenshot here -->

![Modify Country Screen](screenshots/modify-country.png)

### 4. Database Operations

**Screenshot:**

<!-- Insert database operations screenshot here -->

![Database Operations](screenshots/database-operations.png)

---

## Result

Thus, a Country Currency Management Android application was successfully designed and implemented using Android Studio, Java, XML, and SQLite. The application supports adding, displaying, updating, and deleting country and currency records. All database operations were tested successfully.
