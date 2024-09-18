
# Testing

Our testing for the cloud system was as follows:
## 1. **Testing connection to WiFi**

This was done using the `network` package, and trying several different configurations. Some issues we encountered were:
1. Finding the right package to connect to WiFi
2. Setting up the code to connect using the SSID and PASSWORD of the network
3. Choosing the right WiFi
   - we found that the Pico W only picked up the 2.4GHz WiFi option of a split band router, and this took some time to troubleshoot

## 2. **Testing Cloud Systems**

We performed countless tests on uploading a sample JSON object to the several cloud services we initially tried (AWS, GCP, MongoDB). As mentioned in the [[Design Choices]] page, the main issue was finding an HTTP API that did not require substantial authentication protocol. Eventually, we found this in Firebase's Realtime Database. 

Tests on the cloud service consisted of a single POST request sent via the `urequest` package after connecting to WiFi. We observed the resulting response, and changed out architecture until our response was as we wanted, and the sample JSON object was uploaded successfully to the cloud.