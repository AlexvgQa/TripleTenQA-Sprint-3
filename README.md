# Test-design-for-web-applications-Urban-Routes
Proyecto 3

## Descripción General del Proyecto

Urban Routes es una aplicación de servicios de transporte que permite a los usuarios reservar diferentes tipos de vehículos según sus necesidades. Durante el tercer sprint, se realizó una evaluación exhaustiva de las funcionalidades principales y secundarias de la aplicación, enfocándose en cuatro áreas críticas:

<a href="https://docs.google.com/spreadsheets/d/15OoUrPPq-0A16HsytJiL_m7YLFbM8Z9-/edit?usp=drive_link&ouid=106582061342206139422&rtpof=true&sd=true" target="_blank">
 📊​ Archivo original 
</a>

### Alcance del Análisis

1. **Diseño e Interfaz de Usuario**
   - Validación efectiva de 20 elementos de interfaz
   - Pruebas de compatibilidad en Chrome y Firefox
   - Evaluación de elementos visuales y experiencia de usuario
   - Verificación de responsividad y elementos interactivos

2. **Sistema de Método de Pago**
   - Validación de campos de tarjeta de crédito
   - Pruebas de seguridad en transacciones
   - Verificación de formatos y validaciones
   - Evaluación de mensajes de error y confirmación

3. **Lógica del Botón de Reserva**
   - Pruebas de flujo de reservación
   - Validación de estados y transiciones
   - Verificación de condiciones previas
   - Evaluación de casos de error y excepciones

4. **Funcionalidad de Alquiler**
   - Pruebas de proceso completo de alquiler
   - Validación de temporizadores y costos
   - Verificación de cancelaciones y modificaciones
   - Evaluación de estados del vehículo
  
### Metodología Implementada

- **Enfoque de Pruebas**:
  - Pruebas de regresión
  - Pruebas funcionales
  - Pruebas de interfaz
  - Validación de campos
  - Pruebas de integración

- **Herramientas Utilizadas**:
  - Navegadores: Chrome y Firefox
  - Resoluciones: 1920x1080 y 800x600
  - Sistema de seguimiento: Jira
  - Documentación: Excel para registro y seguimiento

### Métricas Generales

- Total de casos de prueba: 50
- Casos aprobados: 30 (60%)
- Casos no aprobados: 20 (40%)
- Bugs identificados: 20
- Severidades críticas: 1
- Severidades altas: 7
- Severidades medias: 8
- Severidades bajas: 4

### Hallazgos Significativos

1. **Problemas Críticos**:
   - Validaciones inconsistentes en pagos
   - Fallos en el flujo de reserva
   - Problemas de visualización en mapas
   - Errores en temporizadores
   - Inconsistencias en cancelaciones

2. **Áreas de Mejora**:
   - Sistema de validación de tarjetas
   - Flujo de reserva y cancelación
   - Visualización de vehículos en mapa
   - Gestión de estados de reserva
   - Manejo de temporizadores

3. **Impacto en Usuario Final**:
   - Experiencia de usuario afectada en pagos
   - Confusión en proceso de reserva
   - Problemas de visibilidad de vehículos
   - Inconsistencias en cancelaciones
   - Dificultades en validación de documentos

El presente análisis establece un fundamento adecuado para determinar y clasificar las mejoras requeridas previas a la próxima actualización del sistema Urban Routes.
Análisis detallado de cada pestaña:

# Tab 1: Lista de Comprobación del Diseño

## Resumen de Resultados
| Estado | Chrome | Firefox |
|--------|---------|----------|
| Aprobado | 13 | 13 |
| No Aprobado | 7 | 7 |
| Total de Casos | 20 | 20 |

## Principales Hallazgos

| Categoría | Descripción | Estado | Bug ID |
|-----------|-------------|---------|---------|
| UI/UX | Problemas con luz de discoteca | No Aprobado | AVGQA3S-1 |
| Funcionalidad Premium | Opción en selección de unidades para copas frías | No Aprobado | AVGQA3S-2 |
| Interacción | Usuario no puede elegir automóvil en mapa | No Aprobado | AVGQA3S-3 |
| Visualización | Problemas con coches disponibles en mapa | No Aprobado | AVGQA3S-4 |
| Interacción/ Visualización | Faltan ventanas emergentes ya diseñadas | No Aprobado | AVGQA3S-5, AVGQA3S-6, AVGQA3S-7 |

# Tab 2: Lista de Comprobación de Método de Pago

## Resumen de Validaciones
| Categoría | Total | Aprobados | No Aprobados |
|-----------|--------|------------|--------------|
| Campos de Tarjeta | 14 | 9 | 5 |
| Validaciones | 6 | 4 | 2 |

## Principales Issues

| ID | Descripción | Severidad |
|----|-------------|-----------|
| AVGQA3S-10 | Validación incorrecta de 11 caracteres | Alta |
| AVGQA3S-11 | Espacios no se añaden automáticamente | Baja |
| AVGQA3S-12 | Código permite ingresar más dígitos | Alta |
| AVGQA3S-13 | Acepta letras en número de tarjeta | Medio |
| AVGQA3S-14 | Acepta más de 12 caracteres en número de tarjeta | Medio |
| AVGQA3S-15 | Método de pago no muestra los últimos 4 dígitos | Medio |
| AVGQA3S-16 | Código permite ingresar valores fuera de rango | Medio |

# Tab 3: Casos de Prueba para el Botón de Reserva

## Resultados de Pruebas
| ID | Escenario | Estado | Observaciones |
|----|-----------|--------|---------------|
| BR-1 | Campos completos | Aprobado | - |
| BR-2 | Sin licencia | No Aprobado | AVGQA3S-17 |
| BR-3 | Sin método de pago | No Aprobado | AVGQA3S-18 |
| BR-4 | Borrado de direcciones | Aprobado | - |
| BR-5 | Campos incompletos | Aprobado | - |

# Tab 4: Casos de Prueba para el Alquiler

## Casos de Prueba
| ID | Escenario | Estado | Bug ID |
|----|-----------|--------|---------|
| p-1 | Reserva completa | Aprobado | - |
| p-2 | Campos vacíos | No Aprobado | AVGQA3S-19 |
| p-3 | Temporizador | No Aprobado | AVGQA3S-20 |
| p-4 | Cancelación | No Aprobado | AVGQA3S-23 |
| p-5 | Tiempo de espera | No Aprobado | AVGQA3S-24 |

## Resumen de Issues Críticos
1. Validaciones de tarjeta inconsistentes
2. Problemas con el flujo de reserva
3. Fallas en el temporizador
4. Problemas de cancelación
5. Validaciones de campos incompletas

## Documentos a considerar 
Archivos

Requisitos [Functionality](https://practicum-content.s3.us-west-1.amazonaws.com/new-markets/qa-sprint-3/ES/v6/Requisitos_para_la_funcionalidad_Compartir_un_auto.pdf)
Figma [Desing](https://www.figma.com/design/I6nSmK36O9DINiDCYZsZeS/Urban-Routes-ES)
