# Welcome to the react-native-firebase wiki!

## REST and General APIs
### [Food Data Central API](https://fdc.nal.usda.gov/api-guide.html)
This API was used to retrieve the nutrition facts of scanned food items. The barcode scan function of the app would parse the FDC ID from the packaging and send it to the "/food/{fdcId}" endpoint.

### [Google Authentication API](https://firebase.google.com/docs/auth/web/google-signin)
This API was used to integrate Google's authentication service with our login screen. Upon tapping a "Sign In with Google" button on the login screen, a Safari popup window will prompt the user to authenticate with a Google account of their choice.

### [Firestore](https://firebase.google.com/docs/reference/js/firestore_)
This API was used to store and query collections and documents from GCP Firestore, a database service leveraged through Firebase.