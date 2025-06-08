# REST API with FastAPI
* FastAPI
* Data validation with [Pydantic](https://docs.pydantic.dev/)
* Database with MySQL
* Caching with Redis
* Testing
  * Postman
  * Pytest and [Pytest-mock](https://github.com/pytest-dev/pytest-mock/)

## 0. Dependencies of project
```
fastapi
uvicorn 
pydantic 
mysql-connector-python

pytest
```

## 1. CRUD appplication

Data model
```
class DBModel(BaseModel):
    username: str
    password: str
    email: str
```

Database connection
```
mydb = mysql.connector.connect(
    host="localhost",
    user="user01",
    password="password01",
    database="my_database"
)

# Create a cursor object
cursor = mydb.cursor()
```

Develope API
```
app = FastAPI()

# Get all users
@app.get("/users", status_code=status.HTTP_200_OK)
def select_users():
    select_query = "SELECT * FROM users"
    cursor.execute(select_query)
    results = cursor.fetchall()
    return results

# Create a new user
@app.post("/users", status_code=status.HTTP_201_CREATED)
def insert_user(user: DBModel):
    # Hash the password using SHA-256
    hashed_password = hashlib.sha256(user.password.encode()).hexdigest()

    insert_query = """
    INSERT INTO users (username, password, email)
    VALUES (%s, %s, %s)
    """
    values = (user.username, hashed_password, user.email)

    try:
        cursor.execute(insert_query, values)
        mydb.commit()
    except mysql.connector.Error as err:
        raise HTTPException(status_code=400, detail=f"Error: {err}")

    return {"message": "User inserted successfully"}
```

Run
```
$uvicorn single_file:app --host 0.0.0.0 --port 8080
```



## 2. Testing with Postman
* Run postman in command line with [newman](https://www.npmjs.com/package/newman)


## 3. Testing with Pytest
* [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/)
```
from fastapi.testclient import TestClient
from single_file import app

class TestUsersAPI:
    
    client = TestClient(app)

    def test_success_with_insert_user(_self):
        sample_user = {
            "username": "testuser",
            "password": "testpassword",
            "email": "testemail"
        }
        response = _self.client.post("/users", json=sample_user)
        assert response.status_code == 201
        assert response.json() == {"message": "User inserted successfully"}

    def test_success_with_get_all_users(_self):
        response = _self.client.get("/users")
        assert response.status_code == 200
        assert isinstance(response.json(), list)
        assert len(response.json()) > 0
```

Run test
```
$pytest
```


## 4. Refactor or Improve structure
* Single Responsibility Principle


## 5. Improve performance
* Use connection pool for database connection
  * [MySQL](https://dev.mysql.com/doc/connector-python/en/connector-python-connection-pooling.html)