# Conversor de Monedas 💱

Una aplicación de consola en Java sencilla para convertir entre más de 160 monedas del mundo en tiempo real usando **ExchangeRate-API**.

## ✨ Características Principales
- Convierte entre más de 160 monedas.
- Tasas de cambio actualizadas al momento.
- Menú fácil de usar e intuitivo.
- Seguro (tu API Key se mantiene privada).

## 🚀 Cómo empezar

### 1. Requisitos previos
- Tener **Java 21 o superior** instalado en tu computadora.
- Una conexión a Internet.
- Una **API Key** gratuita. Puedes obtenerla registrándote en [ExchangeRate-API](https://www.exchangerate-api.com/).

### 2. Configuración de la API Key
Para que el programa funcione, necesitas decirle cuál es tu API Key. Sigue estos pasos:
1. En la carpeta principal del proyecto, crea un archivo llamado `config.properties`.
2. Abre ese archivo y escribe lo siguiente, reemplazando con tu clave real:

```properties
exchange.api.key=TU_API_KEY_AQUI
```
*(⚠️ Importante: Este archivo está protegido y no se subirá a Internet si usas Git, para que tu clave esté a salvo).*

### 3. Ejecutar el programa

**Si usas la terminal:**
Abre la consola en la carpeta del proyecto y ejecuta estos comandos:
```bash
# 1. Compilar el código
javac -cp "lib/gson-2.13.2.jar" -d out src/**/*.java

# 2. Iniciar la aplicación
java -cp "out;lib/gson-2.13.2.jar" Main  # (En Windows usa ; en lugar de : )
```

**Si usas IntelliJ IDEA o Eclipse:**
1. Abre el proyecto en tu editor.
2. Asegúrate de tener configurado Java 21+.
3. Ejecuta el archivo `Main.java`.

## 🎮 ¿Cómo se usa?
1. Al iniciar, verás una lista numerada con todas las monedas disponibles.
2. Escribe el **número** de la moneda de origen (la que tienes) y presiona Enter.
3. Escribe el **número** de la moneda de destino (a la que quieres cambiar).
4. Ingresa la cantidad de dinero.
5. ¡Listo! La pantalla te mostrará el resultado de la conversión.
6. Puedes seguir convirtiendo o elegir la opción "Salir" para cerrar el programa.

## 🛠️ Con qué está hecho
- **Java 21**
- **Biblioteca Gson** (incluida en la carpeta `lib/` para procesar los datos de la API).
- **ExchangeRate-API** (para obtener los precios de las monedas).

---
*Desarrollado como proyecto de práctica para el programa ALURA LATAM.*
