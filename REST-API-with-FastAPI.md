# REST API with FastAPI
* FastAPI
* Data validation with [Pydantic](https://docs.pydantic.dev/)
* Database with [SQLite](https://docs.python.org/3/library/sqlite3.html)
* Testing
  * Postman
  * Pytest

## 0. Dependencies of project
```
fastapi
uvicorn 
pydantic 
pytest
coverage
```

## 1. CRUD appplication

Data model
```
from pydantic import BaseModel

class DBModel(BaseModel):
    username: str
    password: str
    email: str
```

Database connection
```
import sqlite3
def create_connection():
    """Create a database connection to the SQLite database."""
    con = sqlite3.connect("users.db")  

    # DROP and Create table if it doesn't exist
    con.execute('''
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        password TEXT NOT NULL,
        email TEXT NOT NULL
    )''')
    con.commit()
    return con
```

Develop API
```
# Create REST API with FastAPI
from fastapi import FastAPI, HTTPException
app = FastAPI()

@app.post("/users/", status_code=201)
def create_user(user: DBModel):
    # password with sha256
    import hashlib
    user.password = hashlib.sha256(user.password.encode()).hexdigest()
    # Check if the user already exists
    con = create_connection()
    cursor = con.execute('''
    SELECT * FROM users WHERE username = ?''', (user.username,))
    if cursor.fetchone():
        raise HTTPException(status_code=400, detail="Username already exists")
    # Insert the new user into the database
    try:
        con.execute('''
        INSERT INTO users (username, password, email)
        VALUES (?, ?, ?)''', (user.username, user.password, user.email))
        con.commit()
        return {"message": "User created successfully"}
    except sqlite3.IntegrityError:
        raise HTTPException(status_code=400, detail="Username already exists")
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
    
@app.get("/users/{id}")
def get_user(id: str):
    con = create_connection()
    cursor = con.execute('''SELECT id, username, password, email FROM users WHERE id = ?''', (id,))
    user = cursor.fetchone()
    if user:
        return {"id": user[0], "username": user[1], "password": user[2], "email": user[3]}
    else:
        raise HTTPException(status_code=404, detail="User not found")

@app.get("/users/")
def get_all_users():
    con = create_connection()
    cursor = con.execute('''SELECT id, username, password, email FROM users''')
    users = cursor.fetchall()
    return [{"id": user[0], "username": user[1], "password": user[2], "email": user[3]} for user in users]

```

Run
```
$fastapi dev step01.py
```

List of URLs
* Server started at http://127.0.0.1:8000
* Documentation at http://127.0.0.1:8000/docs


## 2. Testing with Postman
* Run postman in command line with [newman](https://www.npmjs.com/package/newman)


## 3. Testing with Pytest
* [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/)
```
from fastapi.testclient import TestClient
from step01 import app, create_connection

class TestUsersAPI:
    
    client = TestClient(app)

    def test_success_with_insert_user(_self):
        # Delete all existing users to ensure a clean state for testing
        con = create_connection()
        con.execute('DELETE FROM users')
        con.commit()
        # Sample user data for testing
        sample_user = {
            "username": "testuser",
            "password": "testpassword",
            "email": "testemail"
        }
        response = _self.client.post("/users", json=sample_user)
        assert response.status_code == 201
        assert response.json() == {"message": "User created successfully"}

    def test_success_with_get_all_users(_self):
        response = _self.client.get("/users")
        assert response.status_code == 200
        assert isinstance(response.json(), list)
        assert len(response.json()) > 0
```

Run test
```
$pytest -v
```

Run with [code coverage](https://coverage.readthedocs.io/)
```
$coverage run -m pytest
$coverage report -m
```

## 4. Refactor or Improve structure
* Single Responsibility Principle


## 5. Improve performance
* Use connection pool for database connection
  * [MySQL](https://dev.mysql.com/doc/connector-python/en/connector-python-connection-pooling.html)


## More
Get data from HTTP Request Header
```
@app.post("/auth/token")
# token from header 
async def get_token(authorization: str | None = Header(None),):
    if authorization is None:
        return {"error": "Authorization header is missing"}
    
    print(f"Authorization header: {authorization}")
    #expire time = current time + 1 hour
    expire_time = datetime.now() + timedelta(hours=1)
    expire_time = expire_time.strftime("%Y-%m-%d %H:%M:%S%z")
    jwt_token = generate_jwt_token("123", expire_time)
    return {
        "expire": expire_time,
        "token": jwt_token,
    }
```

Generate token with JWT

```
import jwt
from datetime import datetime, timedelta
def generate_jwt_token(user_id: str, expire_time: str) -> str:
    secret_key = "your_secret_key"  # Replace with your actual secret key
    payload = {
        "user_id": 123,
        "username": "johndoe",
        "exp": datetime.now() + timedelta(hours=1),  # Token expiration time
    }

    token = jwt.encode(payload, secret_key, algorithm="HS256")
    return token
```