+ All Required API Permissions
    [- All are enabled by default upon key creation]
    [- Required are google geocoding API, and ___]
    - Directions
    - Geocoding
    - Distance Matrix
    - Maps JS Api

* Instructions for usage
    - First, you will need to create a Google API key with all of the permissions mentioned above.
    - Then you will need to create an environment variable to house the key value. 
    - Label the Variable with the name 'googleMapAPIKey' and the Value with your actual API key.
    - When you run your Spring Boot file with your Angular file, Angular will communicate with 
      your Spring Boot app and will check your environment variables for your API key.
