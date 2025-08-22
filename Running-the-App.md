## Running the App (locally) 🏃‍♂️
To get Gmailish up and running on your development environment:

1. **Prerequisites**: Ensure you have Android Studio (version 4.0+), Node.js (for the backend), and MongoDB installed. The app targets Android API level 26+ for optimal features like modern date handling.


2. **Backend Setup**:
   - Start MongoDB locally (e.g., `mongod` command).
   - Navigate to the backend directory (assuming it's part of the project or a companion repo).
   - Install dependencies: `npm install`.
   - Navigate to the "/server" directory in your shell
   - Run the server: `node app.js`
   
## Running the App (via Dcoker) 🏃‍♂️
1. **Prerequisites**: Ensure you have Android Studio (version 4.0+), Node.js (for the backend), and MongoDB installed. The app targets Android API level 26+ for optimal features like modern date handling.

2. **Backend Setup**:
   - run the backend via Docker using the following steps:

      1. Build and start all containers:

          docker-compose up --build

      2. Run without rebuilding:

          docker-compose up


### The android setup is identical, no matter if your backend is ran locally or via docker 


⚠️ Important: SDK/Path Must Match Your Local Setup

- Ensure the Android SDK path in your project matches your local machine’s SDK location.
    - Check `local.properties` at the project root and ensure it points to your real SDK:
      - Windows:
        sdk.dir=C\:\\Users\\<YOUR_USER>\\AppData\\Local\\Android\\Sdk
      - macOS:
        sdk.dir=/Users/<YOUR_USER>/Library/Android/sdk


3. **Android App Setup**:
   - Open the project in Android Studio.
   - Sync Gradle and build the app.
   - Use an android phone/emulator (any android emulator will work, however we recommend the "Medium Phone API 35" for the best experience) to run it – the backend is accessed via `http://10.0.2.2:3000` .
   - For physical devices, update the URL in code to your machine's IP (e.g., `http://192.168.1.x:3000`).

4. **Testing Offline**: Disable Wi-Fi in the emulator to simulate offline mode and verify queuing/sync behaviors.
