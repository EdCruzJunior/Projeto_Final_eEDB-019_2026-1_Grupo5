FROM apache/airflow:2.8.3-python3.11

USER root

COPY requirements.txt /tmp/

USER airflow
RUN pip install --no-cache-dir \
    --constraint https://raw.githubusercontent.com/apache/airflow/constraints-2.8.3/constraints-3.11.txt \
    -r /tmp/requirements.txt

USER airflow