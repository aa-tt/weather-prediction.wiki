# Dockerized Weather App with Typescript - React - Rxjs for UI, Kotlin - Springboot - Okhttp3 - OpenAPI for API, Redis for Cache, Nginx for reverse proxy, Open Weather API for RealTimeData

Hosted here — http://outorin.life/ (hosted at GCP) or https://d4eqhqi6419gn.cloudfront.net/ (hosted in AWS)

1. **Last thing first** - git repo https://github.com/aa-tt/weather-prediction
2. **First thing first** - architecture diagram and deployment description - AWS and Agnostic
![](https://github.com/aa-tt/weather-prediction/blob/master/awsarchitecture.png)
![](https://github.com/aa-tt/weather-prediction/blob/master/architecture.png)

Coming soon - _Push notifications with message queue and webhook_
Coming soon later - _Historical Data and analytics with cassandra_

3. ### Four horses -

---

a. **API for the application**
The API for the application is going to be a REST API implemented in Kotlin and Springboot, with dependencies like okhttp3, moshi, etc. and would call [Open Weather API](https://openweathermap.org/api) for fetching weather data.
This is going to be a gradle project with build.gradle.kts as script for Gradle.
There would be Okhttp (from [squareup](https://square.github.io/#java)) as http client to call the open weather API.
There would be Moshi (from [squareup](https://square.github.io/#java)) as Json serializer/deserializer.
There would be [Kapt](https://kotlinlang.org/docs/kapt.html) for codegen of Kotlin data classes.

---

b. **Redis for Caching**
Redis will be used to cache the data with ttl 60 minutes fetched from Open Weather (lets be merciful to open source).

---

c. **React for UI**
React 17 with functional components and react hooks.
Webpack as bundler.

---

d. **Nginx for reverse proxy**
Nginx would be used for hosting the application at port 80, reverse proxying and routing.

4. ### Bolts and Nuts in the Quiver-
a. **Consul**
Using consul as secrets store and manager for various secrets and tokens needed in the system.
b. **Github Actions (as Jenkins killer)**
Github actions is for Continuous Integration with help of various workflows those get triggered on push or pull_request
c. **Gitpod.io**
Gitpod is for infrastructure provisioning.
