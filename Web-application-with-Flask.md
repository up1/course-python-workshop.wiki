# Web application with [Flask](https://flask.palletsprojects.com/)


## 1. Install
```
$pip install flask

$pip list
```

Check flask
```
$flask --version

Python 3.13.2
Flask 3.1.1
Werkzeug 3.1.3
```

## 2. Hello World

File `web_01.py`
```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

Run
```
$flask --app web_01 run
```

Open URL in web browser
* http://127.0.0.1:5000

## 3. Working with [HTML Template](https://flask.palletsprojects.com/en/stable/quickstart/#rendering-templates)