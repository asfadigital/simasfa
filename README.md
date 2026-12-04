# simasfa

Repositorio para el proyecto de página web SIMASFA.

**Simulador y analizador de secuencias de balizas ASFA** conforme a la *ETC ASFA FET v1* (agosto 2026), anexo III de la Resolución AESF 5/2026.

## Uso

La página está protegida con contraseña: `index.html` está cifrado (AES-256, StaticCrypt) y se descifra en el navegador al introducir la contraseña. Pide la contraseña al responsable del proyecto.

Una vez descifrada es una página HTML autónoma, sin dependencias externas.

- **Secuencia:** definición de las balizas (tipo, PK, frecuencia, reconocimiento, aumento) y análisis estático según la ETC: asociación de balizas, controles establecidos, curvas con T/T* y valoración de las reglas de ubicación.
- **Simulación:** simulación dinámica con panel repetidor, pulsadores adicionales, combinador general y PVD; conducción manual o automática, supervisión de curvas de control e intervención y registro exportable (CSV / CLS).
- **Tablas ETC:** curvas de control e intervención del anexo 6.3 por control, modo y Tipo de tren.
- **Ayuda:** descripción de las funciones y de los criterios aplicados.

## Versión

`index.html` corresponde a la versión **v4.0** del simulador.
