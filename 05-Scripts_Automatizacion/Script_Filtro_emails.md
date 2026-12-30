Python

```
import re

# 1. Leemos el archivo de logs (usa un nombre genérico de archivo)
with open("emails_log.txt", "r") as file:
    emails_log = file.read()

# 2. Extraemos los emails con la Regex
emails_encontrados = re.findall(r"[a-zA-Z0-9_.-]+@[a-zA-Z0-9_.-]+\.[a-zA-Z]{2,}", emails_log)

# 3. Guardamos los resultados
with open("emails_extraidos.txt", "a") as file:
    for email in emails_encontrados:
        file.write(email + "\n")
```