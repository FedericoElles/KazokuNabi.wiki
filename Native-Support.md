# Native

List of native only functions

## Definition

Is native:

    location.search.indexOf('+native') || GLOBAL.standalone

is iOS

    GLOBAL.ios

##Functions

### Android
Stop geolocation watch

    window._onPause()

Start geolocation watch

    window._onResume

### iOS

If HTML5 Geolocation is disabled (because it always asks for permission)

    window._sendLocationData('positionInitial', 51.249, 6.77576)
    window._sendLocationData('positionUpdate', 51.3, 6.8)
    window._sendLocationData('placeUpdate', 'Deutschland', 'Düsseldorf', 'Teststraße')
    window._sendLocationData('positionUnavailable')

Go to homepage is also a function

    window._goHome()