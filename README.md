# Installation

## Clone repo
Navigate to the folder where you want the repo to be copied to and open a terminal there
```bash
git clone https://github.com/OwusuAfraDora/CloudComputing-Project26-27.git
```
Copy the .env copy file and rename it to just .env

## Change InfluxDB variables in .env file
for this project there is no need to change the password or any other variables inside the .env file. So you can keep these as given (the ones given are also configured in nodered)

## Docker configuration
To build the containers do the following steps
1. Open Docker desktop
2. In de terminal from the folder you just cloned the repo in excecute the following command
```bash
docker compose up --build
```
now you will see that the containers have started in your terminal and also that they are added in docker desktop

# Important: add token for influx in Node-RED !!!

1. Open http://localhost:1880.
2. dubbelclick on a influxdb out node en click on the pencil next to the database server name
   (the database server node).
3. Write the token that is in the .env file into the place for "influx token"
4. click **update** then **done** and **deploy**

### Without this step you will get a 401 error unauthorized and there will be no data in the influxdb

## Navigating
In docker desktop you will see the container running and you can open the container folder to see what images are running inside of it.

| Service | Image / build | Poort | Taak |
|---|---|---|---|
| `mosquitto` | `eclipse-mosquitto:2` | 1883 | MQTT-broker |
| `influxdb` | `influxdb:2` | 8086 | Time series database for our data |
| `nodered` | `./nodered/Dockerfile` (gebaseerd op `nodered/node-red`) | 1880 | Receives Mqtt messages and changes them as needed |
| `controller` | `./controller/Dockerfile` (Python 3.12) | n.v.t. | Generates random data for joystick and buttons every 5 seconds |

## Mosquitto
Used as Mqtt broker where we can send and recieve data published to topics. The topics we use are controller/joystick and controller/buttons
Both topics have a json value, 2 buttons A B and 2 values for the joystick X and Y
| MQTT-topic | Voorbeeldbericht | Measurement | Fields |
|---|---|---|---|
| `controller/joystick` | `{"X": 3, "Y": -7}` | `joystick` | `X`, `Y` (integers, -10 to10) |
| `controller/buttons` | `{"A": 1, "B": 0}` | `buttons` | `A`, `B` (integers, 0 or1) |
## Python controller
Our controller program generates a random value for both our buttons and for the joystick and published them every 5 seconds to their topics.

## NodeRed
The node red is used to subscribe to the mqtt topics to change the data and send it over to our influxdb.

## InfluxDB
Time series database, where we send out data to from our node red, in our bucket controller we have 2 parts one for joystick and one for buttons. The joystick has values X and Y while the buttons has A and B

## Reflection
Josse:
- InfluxDB, Python en Docker Compose
  
Dora:
- Node-RED, CI/CD en MQTT
