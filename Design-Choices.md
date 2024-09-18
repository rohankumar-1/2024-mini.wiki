
# Cloud System

Below are our design choices regarding our cloud system.

## Which cloud platform should we pick?

There are several platforms offering similar services, such as AWS, GCP, Azure, as well as more accessible options such as Firebase and MongoDB. We decided to choose Firebase since it has large amounts of documentation, a simple interface, and no cost.

We had initially tried AWS, MongoDB, and GCP, but the main issue in these platforms is the lack of easy REST API. For example, MongoDB does not currently support a REST API, instead you must use their drivers, and these packages for Python are not available on the Pico W. AWS and GCP had the problem of authorization, where authorizing a POST request took large amounts of setup time, which was simply not convenient.

## Which service within Firebase should we pick?

Firebase offers several storage options:
1. Firestore
2. Storage
3. Realtime Database

When we were choosing which of these options we would use as our storage, we decided on Realtime Database due to the ease of use, as well as the simple HTTP request formatting necessary. For example, Firestore's API needs a long string that contains an API key, which would take a long time to setup and would be harder to maintain. Realtime Database, on the other hand, can be set to public, such that we can automatically POST data to it without setting up authorization.

## Seperate files for the game and uploading to cloud?

We had initially planned to separate the game and the uploading components into seperate files, and then maybe write a bash script or a python script that would run these in sequence, but we decided that this is too complex, and it would be much easier and more straightforward to contain all code into the same file. Therefore, we added new functions into the `exercise_game.py` file to connect to WiFi and upload data to the cloud. 