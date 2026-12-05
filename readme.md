# Calculadora de Promos - Sándwiches de Miga

Página web ligera y apta para celulares que permite calcular el precio de promos de sándwiches de miga combinando pan de miga y fiambres. Listo para subir a **Vercel**.

## Archivos

- `index.html` — Todo el sitio en un solo archivo (HTML + CSS + JavaScript embebido).
- `readme.md` — Este archivo.

## Cómo funciona

1. **Elegí tamaño:** Pan x50 ($6.900) o Pan x100 ($13.800).
2. **Elegí fiambres:** Agregá hasta el máximo permitido (2 fiambres para x50, 3 para x100).
3. **Ingresá gramos:** en múltiplos de 50 (ej: 50, 100, 250, 300).
4. **Total:** se calcula automáticamente: `Precio del pan + Σ (precio por 100g × gramos / 100)`.
5. **WhatsApp:** botón para reservar directamente con el mensaje armado.

## Precios de fiambres (por 100g)

| Fiambre | Precio |
|---------|--------|
| Queso Barra Ilolay | $1.370 |
| Paleta Premium Lario | $870 |
| Jamón Cocido Lario | $1.250 |
| Mortadela Calchaquí | $1.140 |
| Salame Lario | $1.910 |
| Salchichón Primavera Fox | $860 |
| Queso Cardo Fox | $860 |
| Jamón Crudo | $2.480 |

## Reglas de validación

- **Pan x50:** mínimo 500g de fiambre, máximo 2 fiambres distintos.
- **Pan x100:** mínimo 1000g de fiambre, máximo 3 fiambres distintos.
- Los gramos deben ser múltiplo de 50.
- El botón de WhatsApp se habilita solo cuando se cumple el mínimo de gramos.

## Desplegar en Vercel

1. Subí `index.html` y `readme.md` a un repositorio de GitHub, GitLab o Bitbucket.
2. Ingresá a [vercel.com](https://vercel.com), creá un proyecto e importá ese repositorio.
3. Vercel detectará que es un sitio estático y lo desplegará automáticamente. No requiere `package.json`, ni build, ni variables de entorno.

## Contacto (en el footer)

- Teléfono: 261 610 4155
- Dirección: ALGO MÁS ALMACÉN - B° Sgto. Cabral M8 C11
- Horarios: Lun a sab 9 a 13.50 - 17.10 a 21 | Dom 9.30 a 14.20 | miércoles cerrado

## Diseño

- Mobile-first, apto para celulares.
- Un solo archivo, muy liviano (carga rápida en 3G/4G).
- Sin dependencias externas ni frameworks.
