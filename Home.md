# Welcome to the getlocations wiki!

### 1. Copy the following files into your project 
* BaseLocationActivity
* PermissionsManager
* Utils

### 2. Inherit from BaseLocationActivity in the Activity where you want to request location updates.
For Example:

`public class MainActivity extends BaseLocationActivity {`
`...`
`}`

### 3. Override the following methods
   @Override
    protected void onLocationApiReady() {
        binding.btnGetLocations.setEnabled(true);
    }

    @Override
    public void onLocationChanged(Location location) {
        super.onLocationChanged(location);
        String msg = "\nlatitude:" + location.getLatitude() + ", longitude: " + location.getLongitude();
        binding.tvResult.append(msg);
    }
 onLocationApiReady -> Indicates when Location API is ready to request locations
 onLocationChanged -> Receives the current location fetched from GPS

