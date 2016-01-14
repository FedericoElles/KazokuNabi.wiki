# Building the iOS client:

Open Chrome window with mobile emulation and iPhone User Agent

## Open local build:

    http://d.app.localhost:5000/?flag=standalone&force=true

## Test GeoLocation

    window._sendLocationData('positionInitial', 51.249, 6.77576)
    window._sendLocationData('placeUpdate', 'Deutschland', 'Düsseldorf', 'Teststraße')
    window._sendLocationData('positionUpdate', 51.3, 6.8)

## Save HTML source to iOS App