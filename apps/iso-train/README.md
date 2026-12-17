# ISO TRAIN

Aplicación independiente dentro de `capital-tracker`, construida con React, TypeScript y Vite. La interfaz es dark y responsive, tomando iPhone 17 como referencia.

## Ejecutar

```bash
cd apps/iso-train
npm install
npm run dev
```

## Compilar

```bash
npm run build
```

## Estado inicial

El proyecto incluirá dashboard, catálogo de ejercicios, temporizador, progreso, perfil y selector ES/EN. Los datos iniciales se guardan localmente mientras se configura la conexión cloud.

## Google Sheets

Spreadsheet destino: `1F__K4WpE7X9G9zGTWoLtv-baqTZzcKeVgCZibf3NLH8`.

La integración cloud multiusuario requiere OAuth y un backend Apps Script que valide la identidad y autorice cada operación. No se debe publicar la hoja ni exponer credenciales privadas en el navegador. Los datos locales no se consideran sincronizados.