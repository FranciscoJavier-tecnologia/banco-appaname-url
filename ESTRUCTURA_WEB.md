# ESTRUCTURA WEB — BANCO DE CHILE (BENEFICIOS)

Este documento describe cómo están estructuradas las páginas de beneficios
y dónde se encuentra cada dato relevante.

El escarbador **NO interpreta**, **NO inspecciona**, **SOLO LEE** esta definición.

---

## 1. URL RAÍZ DE BENEFICIOS
https://sitiospublicos.bancochile.cl/personas/beneficios

---

## 2. ESTRUCTURA DEL LISTADO DE BENEFICIOS

Cada beneficio se presenta como una **tarjeta clickeable**.

### 2.1 Contenedor de tarjeta
- Tipo: enlace `<a>`
- Selector:


---

### 2.2 Campos dentro de la tarjeta

| Campo | Selector / Fuente |
|-----|------------------|
| comercio_nombre | `p.text-gray-dark` |
| descuento_preview | `p.text-primary` |
| descripcion_corta | `p.text-gray` |
| imagen_beneficio | `<img src>` |
| url_detalle | atributo `href` del `<a.card>` |

---

### 2.3 Acción de navegación
Al hacer clic en **“Conoce Más”** se navega a la página de detalle usando:


---

## 3. ESTRUCTURA DE LA PÁGINA DE DETALLE DEL BENEFICIO

URL tipo:


Ejemplo:
https://sitiospublicos.bancochile.cl/personas/beneficios/detalle/micoca-cola-cl

---

### 3.1 Campos principales

| Campo | Selector / Fuente |
|-----|------------------|
| beneficio_titulo | `h2.beneficio-title` |
| vigencia_texto_original | `p#validez` |
| comercio_url | `<a href target="_blank">` |
| imagen_beneficio | `<img>` |

---

### 3.2 Texto legal y condiciones

- Fuente: contenido textual completo de la página
- Uso:
  - condiciones_legales_completas
  - exclusiones_clave
  - uso_maximo_por_cliente
  - no_acumulable

---

### 3.3 Datos a inferir desde texto

Estos campos **NO tienen selector único** y deben extraerse desde texto:

- vigencia_inicio
- vigencia_fin
- solo_un_dia
- dias_semana_validos
- horario_inicio
- horario_fin
- canal_uso
- medio_pago
- tarjetas_validas
- cuotas
- codigo_descuento
- descuento_tope
- direcciones
- region

---

## 4. CONSIDERACIONES IMPORTANTES

- Si no se menciona horario:
  - se asume válido todo el día
  - se guarda `null`
- Si la vigencia es por un solo día:
  - `solo_un_dia = true`
- La fecha de extracción define el día activo del beneficio
- Los beneficios pueden durar 1 día o varios
- Un comercio puede tener múltiples beneficios activos

---

## 5. CATEGORIZACIÓN DEL BENEFICIO

La categoría se determina por:
- sección del sitio
- texto descriptivo
- contexto del comercio

Valores válidos:
- sky plus
- sabores
- panoramas
- viajes
- mascotas
- bienestar
- sustentable
- catalogo
- delivery
- marcas
