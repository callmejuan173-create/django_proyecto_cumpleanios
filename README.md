# Calcular Cumpleaños (Django)

Aplicación web que calcula la edad y, si hoy es el cumpleaños, muestra una cuenta regresiva.

## Ejecución (Windows)

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python manage.py migrate
python manage.py runserver
```

Abrir http://127.0.0.1:8000/
