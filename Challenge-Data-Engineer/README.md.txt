# Challenge Data Engineer

## Cómo correr
1. Intsalar dependencias:
pip installl -r rquerements.txt

2. Ejecutar pipeline:
python scr/pipeline.py

3. Ejecutar API:
uvicorn api.moin:app --reload

## Decisiones
- Separacion por módulos (cleaning, metrics)
- Uso de pandas para agregaciones

## Mejoras futuras
-Base de datos
-Docker
-Procesamiento Incremental