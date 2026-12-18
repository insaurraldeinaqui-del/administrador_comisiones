# Administrador de comisiones para artistas

Aplicación de escritorio para que artistas gestionen sus comisiones: qué trabajo están haciendo, para quién, cuánto cobran, cuánto les han pagado y en qué estado está cada una.

> **Estado:** WIP, versión 0.1. Pendiente de mejoras.

## Qué hace

- Crear comisiones con cliente, título, precio total, divisa y fecha límite.
- Registrar pagos parciales o totales sobre una comisión.
- Calcular automáticamente el porcentaje pagado.
- Cambiar el estado de la comisión según los pagos y la entrega.
- Eliminar comisiones (con confirmación).
- Guardar todo en un archivo JSON local, sin necesidad de base de datos ni conexión.

## Estados de una comisión

| Estado | Significado |
|---|---|
| `PENDIENTE` | Todavía no se pagó nada. |
| `INCOMPLETA` | Se pagó una parte del total. |
| `PAGADA` | Se pagó el total. |
| `COMPLETA` | Pagada y marcada como entregada. |

Los estados `PENDIENTE`, `INCOMPLETA` y `PAGADA` se actualizan solos al registrar pagos. `COMPLETA` solo se asigna manualmente con el botón **Marcar entregada**, y solo está disponible si la comisión ya está `PAGADA`.

## Divisas soportadas

- ARS (pesos argentinos), por defecto
- USD (dólares)
- EUR (euros)

Para agregar otra, se añade un valor al enum `Divisa` en `Comision.java`.

## Requisitos

- Java 17 o superior
- Maven 3.x

Las dependencias (JavaFX 21.0.2 y Jackson 2.17.0) se descargan solas con Maven.

## Cómo compilar y ejecutar

```bash
# Compilar y generar el JAR
mvn clean package

# Ejecutar
java -jar target/gestor-comisiones-1.0-SNAPSHOT.jar
```

El JAR generado incluye todas las dependencias (se arma con `maven-shade-plugin`). La clase de entrada es `MainLauncher`, que existe para evitar problemas al ejecutar aplicaciones JavaFX desde un JAR.

También se puede abrir el proyecto en un IDE (NetBeans, IntelliJ, etc.) y ejecutar `MainLauncher` o `Main`.

## Cómo se usa

1. **Crear una comisión:** completá cliente, título, precio, divisa y fecha límite (opcional, por defecto es un mes desde hoy) y presioná **Guardar comisión**.
2. **Registrar un pago:** seleccioná una fila de la tabla, escribí el monto abajo y presioná **Registrar pago**. El monto pagado nunca supera el precio total.
3. **Marcar como entregada:** con la comisión ya pagada y seleccionada, presioná **Marcar entregada**.
4. **Eliminar:** seleccioná la fila y presioná **Eliminar**. Pide confirmación y no se puede deshacer.

Los montos aceptan punto o coma como separador decimal (`1500.50` o `1500,50`).

## Dónde se guardan los datos

Las comisiones se guardan en un archivo `comisiones.json` dentro de la carpeta personal del usuario:

- Linux / macOS: `~/comisiones.json`
- Windows: `C:\Users\<usuario>\comisiones.json`

El archivo se crea la primera vez que se guarda una comisión. Se puede hacer una copia de seguridad simplemente copiando ese archivo.

Ejemplo de una entrada:

```json
{
  "id": "C001",
  "cliente": "pepito",
  "titulo": "chibi half body full color",
  "precioTotal": 2400.0,
  "pagado": 2400.0,
  "estado": "COMPLETA",
  "fechaLimite": "2026-08-03",
  "divisa": "ARS"
}
```

El progreso (%) y si está pagada se calculan al vuelo, no se guardan en el archivo.

> El `comisiones.json` que está en la raíz del repositorio es solo un ejemplo. La aplicación lee y escribe el de la carpeta personal del usuario.

## Estructura del proyecto

```
.
├── pom.xml
├── comisiones.json              # ejemplo de datos
└── src/main/
    ├── java/
    │   ├── Main.java                    # Arranca la ventana JavaFX
    │   ├── MainLauncher.java            # Punto de entrada del JAR
    │   ├── Comision.java                # Modelo (datos y lógica de pagos/estados)
    │   ├── ComisionesController.java    # Lógica de la interfaz
    │   ├── ComisionRepository.java      # Lectura y escritura del JSON
    │   └── JsonDatabase.java            # Utilidad genérica de JSON (no usada por ahora)
    └── resources/
        ├── ComisionesView.fxml          # Interfaz principal
        └── Comision.xml                 # Boceto antiguo de la vista (no usado)
```

## Tecnologías

- Java 17
- JavaFX 21 (interfaz)
- Jackson (lectura y escritura de JSON)
- Maven

## Ideas pendientes

- Editar una comisión existente.
- Filtrar y ordenar por estado, cliente o fecha.
- Avisos de fechas límite cercanas.
- Totales por divisa.

## Autor

Inaqui Insaurralde
