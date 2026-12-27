[English](TESTS.md) | **Español**

# 04 · Siete pruebas manuales

**26 de noviembre de 2026 · Consola administrativa**  
Registré estas salidas durante la sesión original. Omití nombres y estilos. Son observaciones históricas y no se volvieron a ejecutar como pruebas automáticas.

| Compradas | Disponibles | Mensaje observado |
| ---: | ---: | --- |
| 1 | 1 | Clase individual pendiente |
| 1 | 0 | Clase individual recibida. Considerar seguimiento |
| 5 | 5 | Paquete sin iniciar |
| 10 | 7 | Paquete activo con siete clases pendientes |
| 15 | 2 | Aviso anticipado de renovación para el equipo |
| 20 | 1 | Aviso de última clase |
| 20 | 0 | Paquete terminado. Consultar si desea renovar |

## Por dónde retomar

1. **Error detectado.** El formulario aceptó 20 como estilo de baile. Rechazar campos vacíos o exclusivamente numéricos y volver a preguntar.
2. **Límites.** Probar texto en lugar de números, un paquete no admitido, un saldo negativo y un saldo superior a la compra. El cero debe seguir siendo válido.
3. **Dos compras.** Quedan tres clases y el alumno compra cinco. Ocho es un saldo acumulado válido aunque supere cinco. Falta decidir cómo conservar vigencias separadas y qué crédito consumir primero.
4. **Reducir repetición.** Mantener la regla de clase individual y unificar las condiciones comunes de los paquetes. Repetir las siete pruebas después del cambio.

---

[Inicio](README.es.md) · [Diseño](DESIGN.es.md) · [Cronología](HISTORY.es.md) · [Python](PYTHON.es.md) · [Pruebas](TESTS.es.md)
