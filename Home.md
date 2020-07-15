# [Native Device Feature](https://docs.expo.io/versions/latest/)


## `ImagePicker`
[`expo-image-picker`](https://docs.expo.io/versions/v38.0.0/sdk/imagepicker/) provides access to the system's UI for selecting images and videos from the phone's library or taking a photo with the camera.

### Installation
```
$ expo install expo-image-picker
```


## `Permissions`
When it comes to adding functionality that can access potentially sensitive information on a user's device, such as their location, or possibly send them possibly unwanted push notifications, you will need to ask the user for their permission first. Unless you've already asked their permission, then no need. And so we have the [`expo-permissions`](https://docs.expo.io/versions/v38.0.0/sdk/permissions/) module.

### Installation
```
$ expo install expo-permissions
```

## `Camera`
[`expo-camera`](https://docs.expo.io/versions/v38.0.0/sdk/camera/) provides a React component that renders a preview for the device's front or back camera. The camera's parameters like zoom, auto focus, white balance, and flash mode are adjustable. With the use of `Camera`, one can also take photos and record videos that are then saved to the app's cache. Morever, the component is also capable of detecting faces and bar codes appearing in the preview. 

### Installation
```
$ expo install expo-camera
```


## `FileSystem`
[`expo-file-system`](https://docs.expo.io/versions/v38.0.0/sdk/filesystem/) provides access to a file system stored locally on the device. Within the Expo client, each app has a separate file system and has no access to the file system of other Expo apps.

### Installation
```
$ expo install expo-file-system
```


## `SQLLite`
[`expo-sqlite`](https://docs.expo.io/versions/v38.0.0/sdk/sqlite/) gives your app access to a database that can be queried through a [WebSQL](https://www.w3.org/TR/webdatabase/)-like API. The database is persisted across restarts of your app.

### Installation
```
$ expo install expo-file-system
```


## `Location`
[`expo-location`](https://docs.expo.io/versions/v38.0.0/sdk/location/) allows reading geolocation information from the device. Your app can poll for the current location or subscribe to location update events.
### Installation
```
$ expo install expo-location
```


## `MapView`
[`react-native-maps`](https://docs.expo.io/versions/latest/sdk/map-view/) provides a Map component that uses Apple Maps or Google Maps on iOS and Google Maps on Android.

```
$ expo install react-native-maps
```