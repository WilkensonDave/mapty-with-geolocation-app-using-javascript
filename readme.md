![Alt text](images/map.PNG)


## Overview
This is a simple workout project where users can click on a map to create new workouts.The workout can be a running or a cycling.

Each time the user clicks on the map, a new form will appear for the user to enter the workout details, and as soon as the user clicks enter, a label will appear on the map with the date of the workout. 

## Features
- Uses the Browser Geolocation API to request the user's location.
- Displays an interactive map using the Leaflet.js library.
- Shows a form for users to log workouts (running or cycling).
- Dynamically updates the form fields based on workout type selection.
- Creates a map marker for each workout using Leaflet.
- Stores and displays a workout history list on the screen.
- Automatically hides the form after submission.
- Reopens the form when the user clicks on the map.
- Centers the map on a workout location when the user clicks on a workout in the list.

## Tech Stack
- JavaScript (ES6 classes)
- HTML
- CSS
- geolocation API
- Leaflet library
- local Storage to save the users workouts.

