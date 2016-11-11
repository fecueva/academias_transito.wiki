#####  ACTUALIZAR LOS PAQUETES DE UBUNTU : 
``` python 
sudo apt-get update
```
#####  INSTALACION DE POSTGRES: 
``` python 
sudo apt-get install postgresql
```
#####  INSTALACION DEL COMANDO POSTGRES CON VERSION 9.3:
``` python 
sudo apt-get install postgresql-server-dev-9.3
```
#####  ENTRAR AL SQL DE POSTGRES CON SUPER USUSARIO:
``` python 
sudo -u postgres psql
```
#####  CREACION DE UNA CONTRASEÑA PARA POSTGRES:
``` python 
postgres=# \password postgres
"aqui va la contraseña"
```
#####  LISTAR PROCESOS RELATIVOS A POSTGRESQL:
``` python 
ps -ef | grep -i postgres
```
#####  VER TODOS LOS PROCESOS DE POSTGRES:
``` python 
service postgresql status
```
#####  ESCUCHAR LAS CONEXIONES:
``` python 
netstat -anut | grep -i listen
```
------------------------------------------------------------------
***POSTGRES***

#####  ENTRAR A POSTGRES CON SUPER USUARIO:
``` python 
sudo -i -u postgres
```
#####  ENTRAR AL SQL DE POSTGRES:
``` python 
psql
```
#####  CREAR UNA BASE DE DATOS CON SU RESPECTIVO DUEÑO:
``` python 
create database base_practica with owner=postgres;
```
#####  SALIR DE LA BASE DE DATOS CREADA Y DE POSTGRES:
``` python 
\q
exit
```
#####  ENTRAR A LA BASE DE DATOS CREADA EN EL LOCALHOST(SERVIDOR LOCAL):
``` python 
psql -h localhost -U postgres base_practica
```
#####  EJEMPLOS SUBIDOS POR PARTE DEL DOCENTE:
``` python 
http://bit.ly/2dow3Es
```

#### EJEMPLO DE COPIAR UNA TABLA "PROVINCIA" CON DELIMITADO DE , : 
``` python 
\COPY provincia(id, nombre) FROM '/home/calosh/Desktop/Practico1/base2.csv' DELIMITER ',' CSV HEADER;
/home/calosh/Desktop
```
#### EJEMPLO POR PARTE DEL DOCENTE:
``` python 
http://bit.ly/2dYpZFy
```

#### EJEMPLO DE COPIAR UNA TABLA "PERSONAS" CON DELIMITADO DE , : 
``` python 
\COPY persons(first_name,last_name,dob,email,la_provincia) FROM '/home/calosh/Desktop/Practico1/base1.csv' DELIMITER ',' CSV HEADER;
```
#### CREACION DE UNA TABLA CON NOMBRE PROVINCIA:
``` python 
CREATE TABLE
provincia
(
	id serial NOT NULL,
	nombre character varying(50),
	CONSTRAINT provincia_pkey PRIMARY KEY(id)
);
```
#### CREACION DE UNA TABLA LLAMADA PAIS
``` python 
 CREATE TABLE pais                                                                                               (     
   idpais serial NOT NULL,                                                                                                                                                          
   codpais serial NOT NULL,
   despais character varying(15),
   CONSTRAINT pais_pkey PRIMARY KEY (idpais)
 );
```

### CREACION DE UNA TABLA LLAMADA REGION 
``` python 
CREATE TABLE  
 region                                                                                       (                                                                                                                                                               
   idregion serial NOT NULL,
   codregion serial NOT NULL,
   desregion character varying(50),
   idpais serial NOT NULL,
   CONSTRAINT region_pkey PRIMARY KEY (idregion),
   CONSTRAINT codpais_fkey FOREIGN KEY (idpais)
       REFERENCES pais (idpais) MATCH SIMPLE
       ON UPDATE NO ACTION ON DELETE NO ACTION
 );
```
#### COPIAR LA TABLA PAIS CON UN DELIMITADOR DE , : 
``` python 
 \COPY pais(idpais, codpais, despais) FROM '/home/jessica/Documentos/academia/Pais.csv' DELIMITER ',' CSV HEADER;
````
#### COPIAR LA TABLA REGION CON UN DELIMITADOR DE , :
``` python
 \COPY region(idregion,codregion, desregion, codpais) FROM '/home/jessica/Documentos/academia/Region.csv' DELIMITER ',' CSV HEADER;
```

#### GUIA PARA SABER UTILIZAR EL FORMATO MARKDOWN PARA LAS WIKIS : 
``` python
https://guides.github.com/features/mastering-markdown/
```
#### INSTALAR LIBRERIAS DE PYTHON
``` python
sudo apt-get install python-dev
sudo apt-get install python-setuptools
```

####BUSCA LAS DEPENDENCIAS DESDE INTERNET PARA PODER PROCEDER A INSTALARLAS : 
``` python
sudo easy_install pip
```

#### EXPLICACION ENTRE LA DIFERENCIA ENTRE PIP, EASY_INSTALL : 
``` python
pip --> Instala DEpendencias y sigue instalacion
easy_install --> Termina instalcion si no se encuentra deoendencias
``` python

#### DJANGO : 
``` python
django.tar.gz
1 Descomprimir
2 cd django/setup.py
	python setup.py install
``` python

#### VIRTUALIZADOR
``` python
sudo pip install virtualenv
```
*** ENTORNOS ***
##### CREACION DE UN ENTORNO
``` python
virtualenv /home/calosh/misentornos/entorno
```
#### ACTIVAR EL ENTORNO
``` python
source /home/calosh/misentornos/entorno/bin/activate
```
# DESACTIVAR EL ENTORNO
``` python
deactivate
```
# instalar controlador de postgresl
pip install psycopg2
pip install ipython
pip install django==1.8


mkdir misdjangos/
django-admin.py startproject miproyecto
cd miproyecto/
python manage.py startapp colegio

# ARchivos en colegio
admin.py  __init__.py  migrations  models.py  tests.py  views.py



git clone https://git.taw.utpl.edu.ec/reroes/academia31-ejemplo.git






------------------------------
1-noviembre-2016

ESTRUCTURA DE UN PROYECTO
Proyecto --> proyecto --settings, utrls, wsgi.py
	     manage.py
	     personal ..
		models.py
		view
		test
		admin
		migrations


Configuracion settings
Templates

Urls
Views
 
Flujo de trabajo de django


git clone https://git.taw.utpl.edu.ec/reroes/academia31-ejemplo.git


---------------------------------------------------------------------------
source /home/daniel/Escritorio/entorno1/bin/activate
cd /home/daniel/Escritorio/entorno1/misdjangos/academia31-ejemplo/proyectoEmpresamo
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
http://127.0.0.1:8000/admin
mostrar personas http://127.0.0.1:8000/personal/personas
mostrar provincias http://127.0.0.1:8000/personal/provincias

----------------------------------------------------------------------------
desde terminal
psql -U postgres -W -h localhost base_transito < /home/salae/Escritorio/entornos/DB/base-respaldo.sql #importar .sql a una base de datos

psql
\password postgres #cambiamos clave de un usuario
create database base_transito with owner=daniel;


psql -h localhost -U postgres base_transito #entrar a la base
\d #ver tabla de una db

select * from vehiculos;

dentro del entorno

django-adimn startproject transito_ec
cd transito_ec

configuracion del settings
------------------------
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'base_transito',
	'USER': 'postgres',
	'PASSWORD': 'primos14',
	'HOST': '127.0.0.1',
	'PORT': '5432',
    }
}
------------------------
python manage.py inspectdb > mimodelo.py
python manage.py startapp autos
agregar el app en el settings
------------------------
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'autos',
)
------------------------
python manage.py makemigrations autos
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

para evitar problemas agregar un return del def en tods las clses para hacerlas mas descriptivas
-------------------------------------
def __unicode__(self):
	return "%s - %s - %s" %(self.placa, self.modelo, self.idtipov.nombretipov)
-------------------------------------
