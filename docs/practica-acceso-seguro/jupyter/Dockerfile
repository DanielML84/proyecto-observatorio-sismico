# Imagen oficial de Jupyter con pandas y numpy ya instalados (los publica el proyecto Jupyter Docker Stacks en quay.io)
FROM quay.io/jupyter/scipy-notebook:latest

# Instalamos lo que le falta al cuaderno: psycopg (hablar con PostgreSQL) y plotly (gráficos)
# --no-cache-dir evita guardar archivos temporales dentro de la imagen
RUN pip install --no-cache-dir "psycopg[binary]" plotly
