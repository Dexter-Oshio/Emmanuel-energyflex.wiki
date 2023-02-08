# **Toy example: Scheduling a battery, from scratch**
## Overview
## 1. Step 1: Installing Flexmeasures and Database 
```code-block:: console
$ docker pull lfenergy/flexmeasures:latest
$ docker pull postgres
$ docker network create flexmeasures_network
$ docker run --rm --name flexmeasures-tutorial-db -e POSTGRES_PASSWORD=fm-db-passwd -e POSTGRES_DB=flexmeasures-db -d --network=flexmeasures_network postgres:latest
$ docker run --rm --name flexmeasures-tutorial-fm --env SQLALCHEMY_DATABASE_URI=postgresql://postgres:fm-db-passwd@flexmeasures-tutorial-db:5432/flexmeasures-db --env SECRET_KEY=notsecret --env FLASK_ENV=development --env LOGGING_LEVEL=INFO -d --network=flexmeasures_network -p 5000:5000 lfenergy/flexmeasures
$ docker exec flexmeasures-tutorial-fm bash -c "flexmeasures db upgrade"
```
```note
*This installs the FlexMeasures platform, and then use Docker to run a postgres database and tell FlexMeasures to create all tables
```
***

![image](https://user-images.githubusercontent.com/110577772/217650508-d4b44d87-157c-4902-b8f1-962ee5b16e34.png)


## 2. Step 2: Adding some structural Data
Hop inside the container and run a terminal there:
```code-block:: console
$ docker exec -it flexmeasures-tutorial-fm bash
```
Let's create a toy account with a battery:
```code-block:: console
$ flexmeasures add toy-account --kind battery
```
And to inspect what we just created:
```code-block:: console
$ flexmeasures show account --id 1
```
![image](https://user-images.githubusercontent.com/110577772/217652733-fdd8f0b5-9cc5-4dfa-b1ae-213b60446ffb.png)

*We can also look at the battery asset in the UI of FlexMeasures (in Docker, the FlexMeasures web server already runs, on your PC you can start it with flexmeasures run). Visit http://localhost:5000/assets (username is “[toy-user@flexmeasures.io](mailto:toy-user%40flexmeasures.io)”, password is “toy-password”) and select “toy-battery”

# 3. Step 3: Adding some price data 
First, we’ll create the csv file with prices (EUR/MWh, see the setup for sensor 3 above) for tomorrow.
```code-block:: console 
TOMORROW=$(date --date="next day" '+%Y-%m-%d')
echo "Hour,Price
${TOMORROW}T00:00:00,10
${TOMORROW}T01:00:00,11
${TOMORROW}T02:00:00,12
${TOMORROW}T03:00:00,15
${TOMORROW}T04:00:00,18
${TOMORROW}T05:00:00,17
${TOMORROW}T06:00:00,10.5
${TOMORROW}T07:00:00,9
${TOMORROW}T08:00:00,9.5
${TOMORROW}T09:00:00,9
${TOMORROW}T10:00:00,8.5
${TOMORROW}T11:00:00,10
${TOMORROW}T12:00:00,8
${TOMORROW}T13:00:00,5
${TOMORROW}T14:00:00,4
${TOMORROW}T15:00:00,4
${TOMORROW}T16:00:00,5.5
${TOMORROW}T17:00:00,8
${TOMORROW}T18:00:00,12
${TOMORROW}T19:00:00,13
${TOMORROW}T20:00:00,14
${TOMORROW}T21:00:00,12.5
${TOMORROW}T22:00:00,10
${TOMORROW}T23:00:00,7" > prices-tomorrow.csv
```
Lets read the .csv file:
```code-block:: console 
$ flexmeasures add beliefs --sensor-id 3 --source toy-user prices-tomorrow.csv --timezone utc
Successfully created beliefs
```
Let’s look at the price data we just loaded:
```code-block:: console 
$ flexmeasures show beliefs --sensor-id 3 --start ${TOMORROW}T01:00:00+01:00 --duration PT24H
``` 
![image](https://user-images.githubusercontent.com/110577772/217655164-f5bbed15-85c5-4433-9b73-d8ccfd38d934.png)

Prices in the [FlexMeasures UI](http://localhost:5000/sensors/3/):
![image](https://user-images.githubusercontent.com/110577772/217655956-e5b67cc3-2015-47c6-b774-37871f8d905e.png)
# 4.  Step 4: Scheduling 
Finally, we can create the schedule, which is the main benefit of FlexMeasures (smart real-time control).
```code-block:: console 
$ flexmeasures add schedule for-storage --sensor-id 2 --consumption-price-sensor 3 \
    --start ${TOMORROW}T07:00+01:00 --duration PT12H \
    --soc-at-start 50% --roundtrip-efficiency 90%
```
After the new schedule has been stored we can view the new price data:
```code-block:: console 
$ flexmeasures show beliefs --sensor-id 2 --start ${TOMORROW}T07:00:00+01:00 --duration PT12H
```
![image](https://user-images.githubusercontent.com/110577772/217657270-d6b62247-6d9c-453f-b491-4645ae00a296.png)

Prices in the [FlexMeasures UI](http://localhost:5000/sensors/3/):

![image](https://user-images.githubusercontent.com/110577772/217657110-993294c7-6069-4849-8c01-f82e7ad0d51b.png)


