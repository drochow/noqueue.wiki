# Running the Frontend of NoQueue

## Running on browser (recommended on Desktop)

- Make sure you have `npm` and `node` installed.

- Navigate to the `/frontend` folder:

```bash
cd frontend
```
  
- Install the needed dependencies (only once)

```bash
npm install
```
  
- Run the application in the browser

```bash
ionic serve
```

This will automatically open your default browser. Go to `View/Developer Tools` to enter the Responsive Design Mode.

## Running on a real device 

Download the Ionic View App from the AppStore.  
Use the following code to view NoQueue : `1c758570`

## Running on a Simulator (not recommended)

### iOS

In order to test the application on an iOS Simulator, you have to install and configure XCode.

```bash
ionic build ios
ionic emulate ios
```

### Android

Running the application on Android includes downloading and setting up Android Studio and Android SDK.

```bash
ionic build android
ionic emulate android
```

