# Configuración

Tener instalado Java JDK 8+.

Clonar el repositorio:

git clone https://github.com/usuario/clinic-lite-db.git
cd clinic-lite-db

# Ejecución en IntelliJ

Abrir el proyecto en IntelliJ (File > Open > carpeta del proyecto).

Ejecutar App.java → Run 'App.main()'.

Usuario por defecto:

ID: admin

Password: admin

# Compilar desde terminal

javac -d out App.java

java -cp out App

# Crear FAT JAR

# Crear archivo de manifiesto
echo Main-Class: App > MANIFEST.MF

# Empaquetar JAR
jar cfm clinic-lite-db.jar MANIFEST.MF -C out .

# Ejecutar JAR
java -jar clinic-lite-db.jar