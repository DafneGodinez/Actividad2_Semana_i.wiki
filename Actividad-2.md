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
Se crea el objeto de la base de datos para publicar los datos en la colección creada
```Python 
firebase = pyrebase.initialize_app(config)
db = firebase.database()

# accesing database in firebase
db = firebase.database()
# reading some atributes of the onKey elements
all_users = db.child("users").get()
```
Método para ordenar los procesos que más consumen memoria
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
Métodos para parsear los datos de frecuencia, memoria y procesos
```Python
def parseFrec():
    tmp_frec = str(psutil.cpu_freq())
    i = tmp_frec.find("current=") + 8
    f = tmp_frec.index(",")
    tmp_frec = tmp_frec[i:f].strip()
    return tmp_frec

def parseMem():
    tmp_mem = str(psutil.virtual_memory())
    i = tmp_mem.find("percent=") + 8
    f = tmp_mem.index(",", i)
    tmp_mem = tmp_mem[i:f].strip()
    return tmp_mem

def parseProc():
    tmp_proc = str(proc[0])
    i = tmp_proc.find("'name':") + 9
    f = tmp_proc.index("'", i)
    tmp_proc = tmp_proc[i:f].strip()
    return tmp_proc
```
Código para obtener los datos, parsearlos y mandarlos, imprime si el update de los datos fue exitoso, y hace un delay para enviar de nuevo datos 
```Python
proc = getListOfProcessSortedByMemory()

while True:
    proc = getListOfProcessSortedByMemory()
    # create your onKey, for label elements
    # update elements
    db.child("users").child("Dafne").push({"frec":str(parseFrec()), "nuc":str(psutil.cpu_count()), "uso":str(psutil.cpu_percent(4)), "mem":str(parseMem()), "proc":str(parseProc())})
    print("Data updated successfully ")
    time.sleep(30)

for users in all_users.each():
    print(users.val())
    print(users.key())
```

Para poder publicar en las demás bases de datos de los equipos, solo se cambia la parte de la configuración y se colocan los datos de cada uno, por ejemplo, para la publicar mis datos en la base de datos de Anthony el código se vería de la siguiente forma:

```Python
config = {
"apiKey" : "AIzaSyD57f8TRtQUYN76L04l-e7QYyVSmROWiNI",
"authDomain" : "esp32-anthony.firebaseapp.com",
"databaseURL" : "https://esp32-anthony-default-rtdb.firebaseio.com",
"projectId" : "esp32-anthony",
"storageBucket" : "esp32-anthony.appspot.com",
"messagingSenderId" : "1031989251866",
"appId" : "1:1031989251866:web:80ebc1ffeeefb86f1ba6a3"
}
```
Y se haría de la misma manera con las demás BD de los compañeros


Visualización en Firebase:

![WhatsApp Image 2022-10-27 at 12 53 54 PM](https://user-images.githubusercontent.com/100607631/198385961-79775508-c1ff-4b7e-88fc-bf57d0b14a3b.jpeg)

![WhatsApp Image 2022-10-27 at 12 53 54 PM(1)](https://user-images.githubusercontent.com/100607631/198385776-d6f7ba39-382c-4fb6-9037-d27dd1bfeb45.jpeg)


Video:

https://youtu.be/C9hbYOXCtgA

Nota:

Por cuestiones de la instalación en mi computadora, no fue posible correr el programa, pero trabajé con Moisés y desde su compu mandé mis datos a los demás 

 

