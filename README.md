# PythonX-Learning-App
🐍 PythonX – Ultimate Python Learning AppAn interactive Python learning application featuring lessons, coding challenges, quizzes, a Python code runner, project library, XP system, and progress tracking. Perfect for beginners learning Python programming.
Let's build TRACKX – Python Location Learning App 📍🐍
We can create a large expandable educational project, rather than manually writing 900,000 lines. The app will demonstrate how location tracking works using the device's permission-based location services.
🚀 TRACKX features
📍 Current location (with permission).
🌍 Latitude and longitude.
🗺️ Map display.
📡 GPS status demonstration.
📌 Save locations locally.
🕒 Location history.
🔐 Permission-based access.
📊 Location information dashboard.
🐍 Python learning examples.
🌐 OpenStreetMap integration.
Privacy: The app will only access the device's location after the user grants permission. No hidden tracking or tracking other people without their consent.
1. Install in Termux
pkg update && pkg upgrade -y
pkg install python nano -y

mkdir TRACKX
cd TRACKX

pip install flask
2. Create app.py
from flask import Flask, request, jsonify, render_template_string
import json
import os
from datetime import datetime

app = Flask(__name__)

DATABASE = "locations.json"


def load_locations():
    if os.path.exists(DATABASE):
        try:
            with open(DATABASE) as f:
                return json.load(f)
        except (json.JSONDecodeError, OSError):
            pass
    return []


def save_locations(locations):
    with open(DATABASE, "w") as f:
        json.dump(locations, f, indent=4)


HTML = """
<!DOCTYPE html>
<html>
<head>
<title>TRACKX</title>

<meta name="viewport"
content="width=device-width, initial-scale=1">

<style>

body {
    background: #080b12;
    color: white;
    font-family: Arial;
    text-align: center;
    padding: 15px;
}

.container {
    max-width: 500px;
    margin: auto;
}

h1 {
    color: #00eaff;
    font-size: 38px;
}

.card {
    background: #141c2c;
    padding: 20px;
    margin: 15px 0;
    border-radius: 15px;
}

button {
    background: #00bcd4;
    color: black;
    border: none;
    padding: 14px;
    border-radius: 10px;
    width: 100%;
    margin: 7px 0;
    font-size: 16px;
}

.value {
    color: #00ff99;
    font-size: 20px;
}

a {
    color: #00eaff;
}

</style>
</head>

<body>

<div class="container">

<h1>📍 TRACKX</h1>

<p>Python Location Learning Dashboard</p>

<div class="card">

<h3>MY LOCATION</h3>

<p>Latitude:</p>
<div id="lat" class="value">Not available</div>

<p>Longitude:</p>
<div id="lon" class="value">Not available</div>

<p id="status">Waiting for permission</p>

<button onclick="getLocation()">
GET MY LOCATION
</button>

<button onclick="saveLocation()">
SAVE MY LOCATION
</button>

</div>

<div class="card">

<h3>MAP</h3>

<a id="map" target="_blank">
Open map after location permission
</a>

</div>

<div class="card">

<h3>LEARNING</h3>

<p>Latitude = North/South position</p>

<p>Longitude = East/West position</p>

<p>GPS = Global Positioning System</p>

</div>

<div class="card">

<h3>LOCATION HISTORY</h3>

<div id="history">No saved locations</div>

<button onclick="loadHistory()">
REFRESH HISTORY
</button>

</div>

</div>

<script>

let latitude = null;
let longitude = null;

function getLocation() {

    const status = document.getElementById("status");

    if (!navigator.geolocation) {
        status.innerText =
            "Geolocation not supported";
        return;
    }

    status.innerText = "Requesting permission...";

    navigator.geolocation.getCurrentPosition(

        function(position) {

            latitude = position.coords.latitude;
            longitude = position.coords.longitude;

            document.getElementById("lat").innerText =
                latitude;

            document.getElementById("lon").innerText =
                longitude;

            document.getElementById("status").innerText =
                "Location received successfully";

            document.getElementById("map").href =
                "https://www.openstreetmap.org/?mlat="
                + latitude + "&mlon=" + longitude;

            document.getElementById("map").innerText =
                "OPEN MY MAP";

        },

        function(error) {

            status.innerText =
                "Permission denied or location unavailable";

        }

    );

}


async function saveLocation() {

    if (latitude === null || longitude === null) {

        alert("Get your location first!");

        return;

    }

    const response = await fetch("/save", {

        method: "POST",

        headers: {
            "Content-Type": "application/json"
        },

        body: JSON.stringify({

            latitude: latitude,
            longitude: longitude

        })

    });

    const result = await response.json();

    alert(result.message);

    loadHistory();

}


async function loadHistory() {

    const response = await fetch("/history");

    const locations = await response.json();

    const history = document.getElementById("history");

    history.innerHTML = "";

    if (locations.length === 0) {

        history.innerText = "No saved locations";

        return;

    }

    locations.forEach(function(item) {

        const p = document.createElement("p");

        p.textContent =
            item.latitude + ", " + item.longitude;

        history.appendChild(p);

    });

}

</script>

</body>
</html>
"""


@app.route("/")
def home():
    return render_template_string(HTML)


@app.route("/save", methods=["POST"])
def save():

    data = request.get_json()

    if not isinstance(data, dict):
        return jsonify({"message": "Invalid data"}), 400

    try:
        lat = float(data["latitude"])
        lon = float(data["longitude"])

        if not (-90 <= lat <= 90):
            raise ValueError()

        if not (-180 <= lon <= 180):
            raise ValueError()

    except (KeyError, TypeError, ValueError):
        return jsonify({"message": "Invalid coordinates"}), 400

    locations = load_locations()

    locations.append({

        "latitude": lat,
        "longitude": lon,

        "time": datetime.now().isoformat()

    })

    save_locations(locations)

    return jsonify({

        "message": "Location saved successfully!"

    })


@app.route("/history")
def history():

    return jsonify(load_locations())


if __name__ == "__main__":

    print("TRACKX LOCATION APP")

    print("Open http://127.0.0.1:5000")

    app.run(
        host="127.0.0.1",
        port=5000,
        debug=False
    )
3. Run the app
python app.py
Open your Android browser:
http://127.0.0.1:5000
Grant location permission when prompted.
Note: Browser location access generally requires HTTPS or localhost. This example runs locally and saves locations on your device.
TRACKX PRO – Next development stage
I can help expand it with a professional interface, live map, location history, GPS accuracy display, and a Python learning course explaining every part of the app.