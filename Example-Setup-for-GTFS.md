This guidance creates a timetraveller instance for the GTFS transit data of Windsor.

1. Make sure to have MongoDB in version 2.4 or later installed.

1. Install required modules:
    
    ```shell
    npm install -g transportation timetraveller-mongodb
    ```

    - [transportation](https://github.com/fnogatz/transportation), to generate GeoJSON traces from the GTFS data
    - [timetraveller-mongodb](https://github.com/fnogatz/timetraveller-mongodb), to store and query the traces

1. Download GTFS data and unzip it:

    ```shell
    wget www.citywindsor.ca/opendata/Lists/OpenData/Attachments/34/google_transit.zip
    unzip google_transit.zip
    ```

1. Import GTFS traces into MongoDB:
    
    ```shell
    transportation positions google_transit | timetraveller-mongodb import Windsor
    ```

1. Create map configuration for Windsor:

    ```shell
    echo "map:
      name: Windsor Transit
      center: [ 42.314937, -83.036363 ]
      zoom: 16

    connector:
      path: timetraveller-mongodb
      db: 
        database: timetraveller_Windsor" > maps/Windsor.yml
    ```

1. Start timetraveller server:

    ```shell
    npm start
    ```

1. Open [http://localhost:3000/Windsor](http://localhost:3000/Windsor)