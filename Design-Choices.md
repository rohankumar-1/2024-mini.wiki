
# Cloud System

## Which cloud platform should we pick?

There are several platforms offering similar services, such as AWS, GCP, Azure, as well as more accessible options such as Firebase and MongoDB. We decided to choose Firebase since it has large amounts of documentation, a simple interface, and no cost.

We had initially tried AWS, MongoDB, and GCP, but the main issue in these platforms is the lack of easy REST API. For example, MongoDB does not currently support a REST API, instead you must use their drivers, and these packages for Python are not available on the Pico W. AWS and GCP had the problem of authorization, where authorizing a POST request took large amounts of setup time, which was simply not convenient.