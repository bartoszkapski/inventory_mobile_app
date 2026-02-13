# Inventory Mobile App

Android app for annual inventory. The users scans product barcodes with the phone camera, and the app communicates with a local Flask server to look up products and build an inventory report.

## How it works

The app uses CameraX and Google ML Kit to scan barcodes in real time. When a barcode is detected and confirmed by the user, it sends a POST request to the server. The server looks up the barcode in a CSV product database (exported from a cash register) and returns the product info. The user then specifies the counted quantity and adds it to the inventory report.

If the barcode is not found in the database, the user can manually enter the product name and it will be stored in a separate list of unknown products.

## Tech stack

Android side:
- Kotlin, Jetpack Compose, Material 3
- CameraX for camera access
- ML Kit Barcode Scanning
- OkHttp for networking
- Moshi for JSON parsing
- Coroutines, ViewModel (MVVM)

Server side (serverv5.py):
- Python, Flask
- Reads product data from a cash register CSV file

## Server endpoints

`POST /send_barcode` takes a barcode, username, and filename. Returns product info and whether the product was already in the inventory.

`POST /add_to_inventory` adds a given quantity of a product to the inventory CSV file.

`POST /set_file` creates a new inventory file (or selects an existing one).

`POST /test_post` and `GET /test` are for testing the connection.

## Running the server

```
https://github.com/bartoszkapski/inventory_app_server
```


