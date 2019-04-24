# Prerrequisitos

Todos los pasos de este documento están realizados para un sistema operativo Ubuntu, en caso de disponer de otro sistema operativo se deberán adaptar a este sistema operativo las instrucciones necesarias para poder ejecutarlas.

## Preparación del entorno

Una vez creadas las bases de datos en MongoDB para cada uno de los nodos, se deberá clonar el repositorio de API-Read en estos:

> Para el nodo asturias
```
git clone https://github.com/antonioalfa22/API-Read.git
```

> Para el nodo brasil
```
git clone -b brasil https://github.com/antonioalfa22/API-Read.git
```

> Para el nodo chicago
```
git clone -b chicago https://github.com/antonioalfa22/API-Read.git
```

El siguiente paso es modificar la ruta almacenada en el fichero `.env` de cada uno de los nodos por la ruta que apunte a su base de datos local.

Una vez cambiadas las rutas solo tendremos que instalar los paquetes mediante `npm install`.
