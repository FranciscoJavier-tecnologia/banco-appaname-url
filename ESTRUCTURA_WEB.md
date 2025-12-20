{
  "empresa": "Banco de Chile",

  "descripcion": "Definición completa y definitiva de la estructura web del sitio de beneficios del Banco de Chile. Este archivo indica qué datos existen, dónde se encuentran en el HTML y qué campos deben inferirse desde texto libre. El escarbador NO inspecciona ni interpreta; solo ejecuta esta definición.",

  "estructura_web": {
    "url_raiz": "https://sitiospublicos.bancochile.cl/personas/beneficios",

    "categorias": {
      "sky_plus": "/alianza-travel-skyplus",
      "sabores": "/sabores",
      "panoramas": "/panoramas",
      "viajes": "/viajes",
      "mascotas": "/mascotas",
      "bienestar": "/bienestar",
      "sustentable": "/sustentable",
      "catalogo": "/programa-travel",
      "delivery": "/delivery",
      "marcas": "/marcas"
    },

    "listado": {
      "tipo_elemento": "tarjeta_beneficio",

      "contenedor_tarjeta": {
        "selector": "a.card",
        "tipo": "link",
        "descripcion": "Cada tarjeta completa es un enlace clickeable al detalle del beneficio"
      },

      "campos_tarjeta": {
        "url_detalle": {
          "fuente": "atributo",
          "selector": "@href"
        },
        "comercio_nombre": {
          "selector": "p.text-gray-dark"
        },
        "descuento_preview": {
          "selector": "p.text-primary"
        },
        "descripcion_corta": {
          "selector": "p.text-gray"
        },
        "imagen_beneficio": {
          "selector": "img",
          "atributo": "src"
        }
      },

      "navegacion": {
        "accion": "seguir_href_contenedor",
        "nota": "El botón 'Conoce Más' no se usa; el href del a.card es la fuente oficial"
      }
    },

    "detalle": {
      "url_tipo": "/personas/beneficios/detalle/{slug}",

      "campos_directos": {
        "beneficio_titulo": {
          "selector": "h2.beneficio-title"
        },
        "vigencia_texto_original": {
          "selector": "p#validez"
        },
        "comercio_url": {
          "selector": "a[href^='http']",
          "atributo": "href"
        },
        "imagen_beneficio": {
          "selector": "img",
          "atributo": "src"
        }
      },

      "texto_completo": {
        "selector": "body",
        "uso": [
          "condiciones_legales_completas",
          "exclusiones_clave",
          "uso_maximo_por_cliente",
          "no_acumulable"
        ]
      }
    }
  },

  "campos_a_inferir_desde_texto": [
    "vigencia_inicio",
    "vigencia_fin",
    "solo_un_dia",
    "dias_semana_validos",
    "horario_inicio",
    "horario_fin",
    "canal_uso",
    "medio_pago",
    "tarjetas_validas",
    "cuotas",
    "codigo_descuento",
    "descuento_tope",
    "direcciones",
    "region"
  ],

  "reglas_generales": {
    "horario_no_especificado": {
      "asumir": "todo_el_dia",
      "valor": null
    },
    "vigencia_un_dia": {
      "condicion": "texto_indica_un_solo_dia",
      "solo_un_dia": true
    },
    "fecha_extraccion": {
      "uso": "define_dia_activo_del_beneficio"
    },
    "multiples_beneficios": {
      "permitido": true,
      "descripcion": "Un comercio puede tener múltiples beneficios activos simultáneamente"
    }
  },

  "categorias_validas": [
    "sky plus",
    "sabores",
    "panoramas",
    "viajes",
    "mascotas",
    "bienestar",
    "sustentable",
    "catalogo",
    "delivery",
    "marcas"
  ],

  "principios_del_sistema": [
    "El escarbador NO interpreta",
    "El escarbador NO inspecciona",
    "El escarbador NO adivina",
    "El escarbador SOLO LEE esta definición"
  ]
}
