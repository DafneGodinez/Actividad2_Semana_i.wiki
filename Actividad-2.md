# Actividad 2 

Desarrollar una base de datos en firebase donde se almacenen los datos recopilados en la actividad 1

Código:

Librerías a utilizar: 

```Python
import time
import psutil
import pyrebase
```

Configuración de mi base de datos

```Python 
config = {
"apiKey": "AIzaSyC7RSVPwD1ZYsX_qQDUxWC_kGHofArUtWA",
"authDomain": "semana-i-esp32-dafne.firebaseapp.com",
"databaseURL": "https://semana-i-esp32-dafne-default-rtdb.firebaseio.com",
"projectId": "semana-i-esp32-dafne",
"storageBucket": "semana-i-esp32-dafne.appspot.com",
"messagingSenderId": "270923728104",
"appId": "1:270923728104:web:8525a5e22d28e1f7a7355d"
}
```

```Python 
firebase = pyrebase.initialize_app(config)
db = firebase.database()

# accesing database in firebase
db = firebase.database()
# reading some atributes of the onKey elements
all_users = db.child("users").get()
```

```Python
```
```Python
```
```Python
```


Resultados:

Video:
