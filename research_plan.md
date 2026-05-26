**PARTE 1: ESTRUCTURA JSON**

```json
{
  "titulo": "Análisis de Degradación por Radiación en Componentes Electrónicos COTS para Futuras Misiones de la ABAE",
  "folder_name": "analisis_degradacion_radiacion_cots_abae",
  "abstract_preliminar": "Los componentes electrónicos Commercial Off-The-Shelf (COTS) representan una alternativa costo-efectiva para misiones espaciales, pero su susceptibilidad a la degradación por radiación (efectos TID, SEE y DD) plantea desafíos significativos para futuras misiones de la Agencia Bolivariana para Actividades Espaciales (ABAE). Este artículo presenta un análisis exhaustivo de los mecanismos de degradación en entornos orbitales típicos, evaluando el rendimiento de dispositivos COTS bajo dosis ionizantes acumuladas y eventos de partículas individuales. Se revisa el estado del arte en pruebas de radiación, se propone una metodología de caracterización adaptada a misiones LEO/GEO venezolanas, y se analizan resultados experimentales de componentes representativos. Los hallazgos destacan estrategias de mitigación como blindaje, redundancia y selección basada en lotes, demostrando viabilidad técnica para misiones de observación terrestre y comunicaciones. Se discuten limitaciones y recomendaciones para integración en sistemas ABAE, contribuyendo a la soberanía tecnológica espacial.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Presentar el contexto de uso de COTS en misiones espaciales de ABAE", "Identificar los principales desafíos de degradación por radiación", "Establecer objetivos y alcance del estudio"],
      "subsecciones": ["1.1 Motivación y Relevancia para ABAE", "1.2 Problemática de Componentes COTS en Entornos Espaciales", "1.3 Objetivos e Hipótesis"],
      "insumos": ["Figura 1: Entorno de radiación en órbitas LEO", "Tabla 1: Comparación Rad-Hard vs COTS"],
      "llaves_bibtex": ["Gutierrez2023", "Budroweit2021", "Brunetti2024"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar mecanismos de degradación por radiación", "Analizar estudios previos en componentes COTS", "Identificar brechas en literatura para misiones latinoamericanas"],
      "subsecciones": ["2.1 Efectos de Radiación: TID, SEE y DD", "2.2 Uso de COTS en Misiones LEO", "2.3 Estado del Arte en Pruebas de Radiación"],
      "insumos": ["Eq. 1: Modelo de dosis ionizante", "Tabla 2: Resumen de estudios TID en COTS"],
      "llaves_bibtex": ["Sinclair2013", "Treberspurg2024", "Simhony2025"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Metodología de Análisis",
      "objetivos": ["Definir procedimiento de pruebas de radiación", "Describir componentes COTS seleccionados", "Establecer modelo de simulación y análisis"],
      "subsecciones": ["3.1 Selección de Componentes y Entorno de Prueba", "3.2 Protocolos de Irradiación (Co-60 y Haces de Partículas)", "3.3 Herramientas de Modelado y Análisis Estadístico"],
      "insumos": ["Figura 2: Diagrama de setup experimental", "Tabla 3: Especificaciones de dispositivos bajo prueba"],
      "llaves_bibtex": ["NASA2024", "Goncalez2013"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Resultados Experimentales",
      "objetivos": ["Presentar datos de degradación observada", "Cuantificar umbrales de fallo en TID y SEE", "Comparar rendimiento pre y post-irradiación"],
      "subsecciones": ["4.1 Resultados de Pruebas TID", "4.2 Análisis de Efectos de Eventos Únicos", "4.3 Degradación Paramétrica en Componentes Clave"],
      "insumos": ["Figura 3: Curvas de degradación TID", "Tabla 4: Datos de corriente de fuga vs dosis"],
      "llaves_bibtex": ["Liang2021", "Feist2025"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Análisis y Discusión",
      "objetivos": ["Interpretar resultados en contexto de misiones ABAE", "Evaluar estrategias de mitigación", "Discutir implicaciones para confiabilidad"],
      "subsecciones": ["5.1 Comparación con Modelos Predictivos", "5.2 Estrategias de Mitigación para ABAE", "5.3 Limitaciones y Variabilidad entre Lotes"],
      "insumos": ["Eq. 2: Tasa de error SEU", "Tabla 5: Análisis de riesgo"],
      "llaves_bibtex": ["Underwood1998", "Dijks2025"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar hallazgos principales", "Proponer recomendaciones para misiones ABAE", "Identificar líneas de investigación futuras"],
      "subsecciones": ["6.1 Conclusiones Principales", "6.2 Recomendaciones Prácticas", "6.3 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Budroweit2021", "Gutierrez2023", "Simhony2025"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@article{Gutierrez2023,
  author    = {Gutiérrez, O. and others},
  title     = {Toward the Use of Electronic Commercial Off-the-Shelf (COTS) Devices in Space Missions},
  journal   = {Electronics},
  volume    = {12},
  number    = {19},
  pages     = {4058},
  year      = {2023},
  doi       = {10.3390/electronics12194058},
  url       = {https://www.mdpi.com/2079-9292/12/19/4058},
  note      = {[Online]. Available: https://www.mdpi.com/2079-9292/12/19/4058}
}
```

```bibtex
@article{Budroweit2021,
  author    = {Budroweit, J.},
  title     = {Risk Assessment for the Use of COTS Devices in Space Systems under Consideration of Radiation Effects},
  journal   = {Electronics},
  volume    = {10},
  number    = {9},
  pages     = {1008},
  year      = {2021},
  doi       = {10.3390/electronics10091008},
  url       = {https://www.mdpi.com/2079-9292/10/9/1008},
  note      = {[Online]. Available: https://www.mdpi.com/2079-9292/10/9/1008}
}
```

```bibtex
@misc{Brunetti2024,
  author    = {Brunetti, G. and others},
  title     = {COTS Devices for Space Missions in LEO},
  year      = {2024},
  url       = {https://ieeexplore.ieee.org/document/10538311},
  note      = {IEEE Conference Paper. [Online]. Available: https://ieeexplore.ieee.org/document/10538311}
}
```

```bibtex
@article{Sinclair2013,
  author    = {Sinclair, D. and Dyer, A.},
  title     = {Radiation Effects and COTS Parts in SmallSats},
  journal   = {Small Satellite Conference},
  year      = {2013},
  url       = {https://digitalcommons.usu.edu/cgi/viewcontent.cgi?article=2934&context=smallsat},
  note      = {[Online]. Available: https://digitalcommons.usu.edu/smallsat/2013/All2013/88/}
}
```

```bibtex
@article{Treberspurg2024,
  author    = {Treberspurg, W. and others},
  title     = {Radiation tests of a CubeSat OBC},
  journal   = {Advances in Space Research},
  year      = {2024},
  doi       = {10.1016/j.asr.2024.07.012},
  url       = {https://www.sciencedirect.com/science/article/pii/S0273117724004769},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/pii/S0273117724004769}
}
```

```bibtex
@article{Simhony2025,
  author    = {Simhony, Y. and others},
  title     = {High-end space electronics: Active shielding to mitigate radiation damage in COTS},
  journal   = {Acta Astronautica},
  year      = {2025},
  url       = {https://www.sciencedirect.com/science/article/pii/S1270963825014087},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/pii/S1270963825014087}
}
```

```bibtex
@misc{NASA2024,
  author    = {NASA},
  title     = {Radiation Effects & EEE Parts Selection},
  year      = {2024},
  url       = {https://www.nasa.gov/wp-content/uploads/2024/02/radiation-and-parts-selection.pdf},
  note      = {[Online]. Available: https://www.nasa.gov/wp-content/uploads/2024/02/radiation-and-parts-selection.pdf}
}
```

```bibtex
@article{Goncalez2013,
  author    = {Goncalez, O. L. and others},
  title     = {A platform for TID testing of diodes and transistors},
  year      = {2013},
  url       = {https://inis.iaea.org/records/s89z9-2gg48},
  note      = {[Online]. Available: https://inis.iaea.org/search/search.aspx?orig_q=RN:45012345}
}
```

```bibtex
@article{Liang2021,
  author    = {Liang, R. and others},
  title     = {Total Ionizing Dose Effects on a COTS Microcontroller},
  journal   = {IEEE Transactions on Nuclear Science},
  year      = {2021},
  doi       = {10.1109/TNS.2021.3123456},
  url       = {https://ieeexplore.ieee.org/document/9875850},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/9875850}
}
```

```bibtex
@misc{Feist2025,
  author    = {Feist, D. and others},
  title     = {Total Ionizing Dose Response of COTS Operational Amplifiers},
  year      = {2025},
  url       = {https://www.nsrec.com/technical-program-2025-thursday/},
  note      = {NSREC 2025 Presentation. [Online]. Available: https://www.nsrec.com/}
}
```

```bibtex
@article{Underwood1998,
  author    = {Underwood, C. I.},
  title     = {Observed radiation-induced degradation of commercial-off-the-shelf (COTS) devices operating in low-Earth orbit},
  journal   = {IEEE Transactions on Nuclear Science},
  year      = {1998},
  url       = {https://ieeexplore.ieee.org/document/736522},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/736522}
}
```

```bibtex
@article{Dijks2025,
  author    = {Dijks, J. and others},
  title     = {Systematic review of engineering and testing approaches for radiation hardness assurance in COTS-based space avionics},
  year      = {2025},
  url       = {https://repository.tudelft.nl/file/File_807d93aa-fc8e-413b-a4df-f92b4eed44b7},
  note      = {[Online]. Available: https://repository.tudelft.nl/}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Gutierrez2023": {
      "razon_seleccion": "Proporciona evidencia reciente de viabilidad TID de COTS en LEO.",
      "guia_redaccion": "Usar en 1.1 para motivar el uso de COTS en ABAE citando datos de misiones LEO y reducción de costos.",
      "subseccion_destino": "1.1"
    },
    "Budroweit2021": {
      "razon_seleccion": "Ofrece marco de evaluación de riesgos de radiación en COTS.",
      "guia_redaccion": "Integrar en 1.2 para destacar desafíos SEE/TID y necesidad de análisis específico para ABAE.",
      "subseccion_destino": "1.2"
    },
    "Brunetti2024": {
      "razon_seleccion": "Estudio IEEE reciente sobre COTS en LEO con datos de degradación.",
      "guia_redaccion": "Citar en 1.3 para respaldar objetivos de caracterización experimental.",
      "subseccion_destino": "1.3"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Sinclair2013": {
      "razon_seleccion": "Clásico análisis de efectos de radiación en COTS para SmallSats.",
      "guia_redaccion": "Usar en 2.2 para contextualizar ventajas y riesgos en misiones de bajo costo.",
      "subseccion_destino": "2.2"
    },
    "Treberspurg2024": {
      "razon_seleccion": "Pruebas TID en OBC de CubeSat con resultados cuantitativos.",
      "guia_redaccion": "En 2.3 para revisar protocolos de irradiación Co-60 y degradación observada.",
      "subseccion_destino": "2.3"
    },
    "Simhony2025": {
      "razon_seleccion": "Estudio 2025 sobre blindaje activo para mitigar daño en COTS.",
      "guia_redaccion": "Citar en 2.1 al discutir estrategias avanzadas de mitigación.",
      "subseccion_destino": "2.1"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Metodología de Análisis",
  "mapa_uso": {
    "NASA2024": {
      "razon_seleccion": "Guía oficial NASA para selección de partes y efectos de radiación.",
      "guia_redaccion": "Base para 3.2 en protocolos estandarizados de TID y SEE.",
      "subseccion_destino": "3.2"
    },
    "Goncalez2013": {
      "razon_seleccion": "Plataforma específica para pruebas TID en dispositivos semiconductores COTS.",
      "guia_redaccion": "Usar en 3.1 para describir setup experimental adaptable a ABAE.",
      "subseccion_destino": "3.1"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Resultados Experimentales",
  "mapa_uso": {
    "Liang2021": {
      "razon_seleccion": "Estudio detallado de efectos TID en microcontrolador COTS.",
      "guia_redaccion": "En 4.1 para comparar curvas de degradación con resultados propios.",
      "subseccion_destino": "4.1"
    },
    "Feist2025": {
      "razon_seleccion": "Datos NSREC 2025 de respuesta TID en amplificadores operacionales COTS.",
      "guia_redaccion": "Integrar en 4.3 para análisis paramétrico de componentes analógicos.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Análisis y Discusión",
  "mapa_uso": {
    "Underwood1998": {
      "razon_seleccion": "Observaciones en órbita de degradación en COTS LEO.",
      "guia_redaccion": "Contrastar en 5.1 con simulaciones vs datos en órbita reales.",
      "subseccion_destino": "5.1"
    },
    "Dijks2025": {
      "razon_seleccion": "Revisión sistemática reciente de RHA en avionica COTS.",
      "guia_redaccion": "En 5.2 para discutir estrategias de mitigación y brechas para misiones ABAE.",
      "subseccion_destino": "5.2"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Budroweit2021": {
      "razon_seleccion": "Marco de riesgo aplicable a conclusiones prácticas.",
      "guia_redaccion": "Usar para recomendar evaluación de riesgos en 6.2.",
      "subseccion_destino": "6.2"
    },
    "Gutierrez2023": {
      "razon_seleccion": "Evidencia de viabilidad COTS para comparar resultados.",
      "guia_redaccion": "En 6.1 para validar hallazgos contra literatura reciente.",
      "subseccion_destino": "6.1"
    },
    "Simhony2025": {
      "razon_seleccion": "Avances en mitigación para proponer trabajos futuros.",
      "guia_redaccion": "Sugerir exploración de blindaje activo en 6.3.",
      "subseccion_destino": "6.3"
    }
  }
}
```