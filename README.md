# Weather Application using Java Servlets & JSP

WeatherApp is a Java-based web application developed using Servlets and JSP that allows users to fetch and view real-time weather information for a given city. The application integrates with the OpenWeatherMap API to retrieve weather data and displays it through a user-friendly interface.

## Features
- Search weather details by city name
- Displays temperature, humidity, wind speed, visibility, and cloud cover
- Real-time weather data using OpenWeatherMap API
- Clean JSP-based UI for displaying results
- Backend processing using Java Servlets

## Tech Stack
- Java
- JSP & Servlets
- HTML, CSS, JavaScript
- Gson (for JSON parsing)
- OpenWeatherMap API
- Apache Tomcat

## How It Works
1. User enters a city name in the UI
2. Servlet receives the request and calls the OpenWeatherMap API
3. Weather data is fetched in JSON format
4. JSON response is parsed using Gson
5. Data is forwarded to JSP and displayed to the user

## How to Run
1. Clone the repository
2. Open the project in IntelliJ IDEA or Eclipse
3. Configure Apache Tomcat server
4. Add Gson library to the project if not already present
5. Get an API key from OpenWeatherMap
6. Replace the API key in the servlet file
7. Run the application on Tomcat
8. Access via browser at `http://localhost:8080/WeatherApp`

## Project Type
Java Web Application (JSP + Servlets)



## Screenshots
![WeatherApp Screenshot](screenshots/1l.jpeg)

![WeatherApp Screenshot](screenshots/2l.jpeg)

![WeatherApp Screenshot](screenshots/3s.jpeg)

## Created by:
- [Darshan Bajgain](https://github.com/darshanbajgain) 

