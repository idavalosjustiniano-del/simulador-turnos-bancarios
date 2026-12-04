# Sistema Simulador de Turnos Bancarios · Simulador Visual

Simulador académico de colas FIFO con atención diferenciada (Estructura de Datos).
Escrito en Java Swing y ejecutado en el navegador con [CheerpJ](https://cheerpj.com).

## Cómo usarlo
- **Sacar ticket**: el cliente elige General (G), Preferencial (P) o Empresas (E) y recibe su código.
- **Atención en caja**: tres cajas llaman según su ciclo.
- **Ver ambas vistas a la vez**: kiosco y cajas lado a lado en la misma pantalla.

| Caja | Ciclo |
|------|-------|
| 1 | G · G · G · P |
| 2 | G · G · G · E |
| 3 | P · E · G |

Si la fila del turno está vacía, la caja pasa a la siguiente categoría de su ciclo.

## Archivos
- `index.html`: página que carga CheerpJ y el simulador.
- `SimuladorBancoGUI.jar`: simulador compilado para Java 8.
