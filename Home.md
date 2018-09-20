# EC463 Mini-Project: Air Quality Monitor

### Contributors:
- Anthony Byrne @abyrne55
- Huzefa Mandviwala @HuzefaMandvi

## Product:
Final deployment can be viewed @ https://airqual.burpg.space/

## Goals:
The goal of this project was to create and deploy an application for air monitoring devices within the household. These theoretical devices are either temperature or humidity monitors. The application should allow secure logging in, receive data from a user's sensors, and plot that data in a friendly way. 

## Methods:
We decided to use the django framework for this project. We thought that the project lent itself nicely to the Model-View-Controller method that django employs - an object-oriented approach where users own sensors and sensors own data points. To store this data, we utilized the built-in SQLite database which is already integrated with django. This database is populated via python scripts, based on the defined models (i.e. sensors and datapoints).

The models we built are fairly simple. A *sensor* has a friendly name, an owner (a user on the site), an API key, a unit of measurement, and finally contains the data associated with it. For sanity, we also implemented a maximum and minimum value, defined by the user, which the sensor should operate within. If the sensor were to exceed these defined bounds, it would trigger a "malfunction" boolean, signifying that something has gone wrong.

For authentication, we implemented the django built-in authentication system. Users can register on the website, and passwords are stored securely (hashed) in the backend. The admin user never has access to the raw text of a user's password, as this is unnecessary for authentication and unsecure. Users can register themselves, add sensors, view all of their own sensors, and view a plot of data from each sensor.

We utilized a javascript library called chart.js in order to plot the incoming data. The data for a given sensor is fed to the chart library, which constructs pretty graphs on the front end.

Finally, in order to simulate a sensor, we wrote a simple python script. It randomly pings the API with sample data (between 0.0-100.0) on one of a few test sensors every 5-30 seconds. 

In order to actually send data, a GET request is sent to the url:

`<base url>/add/<sensor_id> `

along with an API key string and a decimal value. API keys are unique to each sensor, and any requests that do not use the valid API key for a given sensor are rejected. 

![Sensor Information Flow Diagram](https://github.com/abyrne55/air-quality-monitor/blob/master/doc/SensorInfoFlowchart.png)

