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
def getListOfProcessSortedByMemory():
    '''
    Get list of running process sorted by Memory Usage
    '''
    listOfProcObjects = []
    # Iterate over the list
    for proc in psutil.process_iter():
       try:
           # Fetch process details as dict
           pinfo = proc.as_dict(attrs=['pid', 'name', 'username'])
           pinfo['vms'] = proc.memory_info().vms / (1024 * 1024)
           # Append dict to list
           listOfProcObjects.append(pinfo);
       except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
           pass
    # Sort list of dict by key vms i.e. memory usage
    listOfProcObjects = sorted(listOfProcObjects, key=lambda procObj: procObj['vms'], reverse=True)
    return listOfProcObjects

```
```Python
```
```Python
```


Resultados:

Video:
