# Kata 2 - Entrada, salida y carga de datos

## Objetivo de la entrega
La Kata 2 consiste en un programa que aproveche las clases InputStream y OutputStream de Java para la lectura de un conjunto de datos CSV desde fuentes locales (FileInputStream) y en línea (URLOpenStream).

Seguido de la lectura se ofrecen funciones de manipulación y exportación de los datos extraídos en forma de salida estándar o archivo.

## Cómo compilar y ejecutar
El proyecto está pensado para ser abierto y compilado desde Intellij Idea siguiendo su configuración por defecto.

Para la ejecución, se puede optar igualmente por Intellij Idea o, desde el fichero raíz del proyecto, ejecutar
`java -classpath out/production/k2/ Main`
Respetando la versión JDK

## Dependencias y versión de JDK
JDK Version 27

Sin dependencias externas

## Estructura de la entrega y clases principales
- src
  - software
    - ulpgc
      - Laptop | Define un objeto Laptop con manufactura, modelo y precio.
      - LaptopLoader | Define una interfaz para el manejo de streams sobre objetos Laptop.
      - LaptopLoaderFromFile | Implementación de la interfaz LaptopLoader orientada a archivos.
      - LaptopLoaderFromURL | Implementación de la interfaz LaptopLoader orientada a URL's.
  - Main | Clase principal estándar de un programa Java. ejecuta los métodos de las clases anteriores. 

## Enlace al vídeo explicativo de máximo 7 minutos
https://www.youtube.com/watch?v=endY2rC-OHg

## Descripción breve de cómo se repitió la kata
Como primera repetición de la Kata, se ha optado por una forma alternativa de tratar errores a la inicialmente propuesta. De esta forma se consigue un código más limpio,

Como segunda repetición de la Kata, se añade el método default rawData que obtiene un ByteArrayOutputStream y devuelve una String con los datos crudos leídos.

## Evidencias de verificación o pruebas realizadas
Output del programa
```
[From file] Laptop 0: Apple, MacBook Pro, 1.339,689941
[From URL] Laptop 0: Apple, MacBook Pro, 1.339,689941

Raw data:
Manufacturer,Model Name,Price
Apple,MacBook Pro,1339.69
Apple,Macbook Air,898.94
HP,250 G6,575
Apple,MacBook Pro,2537.45
Apple,MacBook Pro,1803.6
Acer,Aspire 3,400
Apple,MacBook Pro,2139.97
Apple,Macbook Air,1158.7
Asus,ZenBook UX430UN,1495
Acer,Swift 3,770
HP,250 G6,393.9
HP,250 G6,344.99
Apple,MacBook Pro,2439.97
Dell,Inspiron 3567,498.9
Apple,"MacBook 12""",1262.4
Apple,MacBook Pro,1518.55
Dell,Inspiron 3567,745
Apple,MacBook Pro,2858
Lenovo,IdeaPad 320-15IKB,499
Dell,XPS 13,979
Asus,Vivobook E200HA,191.9
Lenovo,Legion Y520-15IKBN,999
HP,255 G6,258
Dell,Inspiron 5379,819
HP,15-BS101nv (i7-8550U/8GB/256GB/FHD/W10),659
Dell,Inspiron 3567,418.64
Apple,MacBook Air,1099
Dell,Inspiron 5570,800
Dell,Latitude 5590,1298
HP,ProBook 470,896
Chuwi,"LapBook 15.6""",244.99
Asus,E402WA-GA010T (E2-6110/2GB/32GB/W10),199
HP,17-ak001nv (A6-9220/4GB/500GB/Radeon,439
Dell,XPS 13,1869
Apple,MacBook Air,998
Lenovo,IdeaPad 120S-14IAP,249
Acer,Aspire 3,367
Dell,Inspiron 5770,979
HP,250 G6,488.69
HP,ProBook 450,879
Asus,X540UA-DM186 (i3-6006U/4GB/1TB/FHD/Linux),389
Dell,Inspiron 7577,1499
Asus,X542UQ-GO005 (i5-7200U/8GB/1TB/GeForce,522.99
Acer,Aspire A515-51G,682
Dell,Inspiron 7773,999
Apple,MacBook Pro,1419
Lenovo,IdeaPad 320-15ISK,369
Asus,Rog Strix,1299
Dell,Inspiron 3567,639
Asus,X751NV-TY001T (N4200/4GB/1TB/GeForce,466
Lenovo,Yoga Book,319
Acer,Aspire A515-51G,841
HP,255 G6,398.49
HP,ProBook 430,1103
Acer,Aspire 3,384
Dell,Inspiron 3576,767.8
HP,15-bs002nv (i3-6006U/4GB/128GB/FHD/W10),439
Asus,VivoBook Max,586.19
MSI,GS73VR 7RG,2449
Asus,X541UA-DM1897 (i3-6006U/4GB/256GB/FHD/Linux),415
Dell,Inspiron 5770,1299
Dell,Vostro 5471,879
Lenovo,IdeaPad 520S-14IKB,599
Asus,UX410UA-GV350T (i5-8250U/8GB/256GB/FHD/W10),941
HP,250 G6,690
Asus,ZenBook Pro,1983
HP,250 G6,438.69
HP,Stream 14-AX040wm,229
Lenovo,V310-15ISK (i5-7200U/4GB/1TB/FHD/W10),549
Asus,FX753VE-GC093 (i7-7700HQ/12GB/1TB/GeForce,949
Microsoft,Surface Laptop,1089
Dell,Inspiron 5370,955
Dell,Inspiron 5570,870
MSI,GL72M 7RDX,1095
Acer,Aspire E5-475,389
Asus,FX503VD-E4022T (i7-7700HQ/8GB/1TB/GeForce,949
Lenovo,IdeaPad 320-15IKBN,519
Dell,Inspiron 5570,855
Acer,Aspire A515-51G-32MX,530
HP,ProBook 470,977
Dell,Latitude 5590,1096.16
Apple,"MacBook 12""",1510
HP,ProBook 440,860
Lenovo,IdeaPad 320-15AST,399
Acer,Aspire 3,395
Dell,Inspiron 7577,1349
HP,Pavilion 15-CK000nv,699
HP,250 G6,598.99
Asus,FX503VM-E4007T (i7-7700HQ/16GB/1TB,1449
Dell,XPS 13,1649
Asus,FX550IK-DM018T (FX-9830P/8GB/1TB/Radeon,699
Acer,Aspire 5,689
HP,Probook 430,1197
Dell,Inspiron 7577,1195
Asus,Zenbook UX430UA,1049
Acer,Spin 5,847
Dell,Inspiron 3567,599.9
Dell,Inspiron 3567,485
Asus,X541UV-DM1439T (i3-7100U/6GB/256GB/GeForce,577
```
