# json-to-excel

Herramienta pequeña para convertir un arreglo de objetos JSON en un archivo Excel (.xlsx).



## Requisitos

- Node.js (recomendado >= 14)
- npm o yarn

Este proyecto usa la librería `xlsx` (SheetJS) para generar el archivo Excel.

## Instalación

1. Clona o descarga este repositorio.
2. Desde la raíz del proyecto ejecuta:

```powershell
npm install
```

Si prefieres instalar sólo la dependencia necesaria:

```powershell
npm install xlsx
```

## Uso

1. Crea un archivo `response.json` en la raíz del proyecto. Debe ser un arreglo de objetos JSON. Ejemplo mínimo:

```json
[{
	"id": 1,
	"nombre": "María Pérez",
	"monto": 1500,
	"fecha": "2025-10-20"
},
{
	"id": 2,
	"nombre": "Juan Gómez",
	"monto": 2300,
	"fecha": "2025-10-21"
}]
```

2. Ejecuta el script principal:

```powershell
node .\app.js
```

3. Se generará un archivo `resultado.xlsx` en la misma carpeta.

## Notas y limitaciones

- El script (`app.js`) asume que `response.json` contiene un arreglo plano de objetos. Si los objetos tienen propiedades anidadas (objetos o arrays dentro de campos), `xlsx.utils.json_to_sheet` las convertirá en valores de tipo objeto/string y puede que no aparezcan como columnas separadas.
- Para estructuras complejas, considera preprocesar/normalizar los objetos JSON (p. ej. aplanar campos anidados) antes de ejecutar el script.
- No se realiza validación avanzada de tipos ni control de errores robusto en el script por simplicidad.

## Ejemplo rápido

- Coloca un `response.json` como el mostrado arriba.
- Ejecuta `node .\app.js`.
- Abre `resultado.xlsx` con Excel o LibreOffice.

## Contribuir

Si quieres mejorar la herramienta (por ejemplo: aplanado de objetos, opciones de nombre de hoja/archivo, o línea de comandos), abre un issue o envía un PR con pruebas y descripción clara del cambio.

## Licencia

Licencia MIT (o agrega la licencia que prefieras).

---

Creado para ARAP (Asociación Romana de Ahorros y Préstamos).
