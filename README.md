# SantiagoAtencia1033256511
Solucion actividad de la Guía de Trabajo No.5.  Servicios - Web

# Calculadora

Proyecto de la asignatura Aplicaciones y servicios web Guia 5.

## Descripción
Calculadora en Python con las operaciones sumar, restar, multiplicar y dividir (con manejo de división por cero).

## Estructura
- `calculadora.py`: funciones de la calculadora.
- `test_calculadora.py`: pruebas automáticas con pytest.
- `requirements.txt`: dependencias del proyecto.
- `.github/workflows/ci.yml`: flujo de CI/CD.

## Ejecutar las pruebas
```bash
pip install -r requirements.txt
pytest -v
```

## CI/CD
Cada vez que se hace un push a la rama `main`, GitHub Actions instala las dependencias y ejecuta las pruebas automáticamente.