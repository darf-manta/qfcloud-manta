# Instrucciones

1. Tener lista una base de datos Postgres, denominada `neondb`, propiedad de `neondb_owner`

2. Clonar el repositorio incluyendo el submódulo

```
git clone --recurse-submodules https://github.com/darf-manta/qfcloud-manta
```

3. Copiar los archivos environment y compose a `QFieldcloud/`

```
cd qfcloud-manta
cp my.env QFieldCloud/.env
cp docker-compose.yml QFieldCloud/
cp docker-compose.override.standalone.yml QFieldCloud/
```

4. Añadir `server blocks` extra a la configuración de `nginx`

```
cat extra.conf.template >> QFieldCloud/docker-nginx/templates/default.conf.template
```

5. Colocar certificados TLS válidos en `QFieldcloud/conf/nginx/certs/`

```
cp /path/to/fullchain.cer QFieldcloud/conf/nginx/certs/
cp /path/to/private.key QFieldcloud/conf/nginx/certs/
```

6. Editar las variables con `"change_me"` en el environment

```
cd QFieldCloud
nano .env
```

7. Construir las imágenes e inicializar los contenedores

```
docker compose build
docker compose up -d
```

8. Ejecutar los comandos post-inicialización descritos en la documentación, véase
https://github.com/opengisch/QFieldCloud#deployment

```
docker compose exec app python manage.py migrate
docker compose exec app python manage.py collectstatic
```

9. Instalar `rclone` en otro servidor para respaldos

10. Editar los `"change_me"` en el siguiente bloque y añadirlo a `~/.config/rclone/rclone.conf`

```
[neon]
type = s3
provider = Neon
access_key_id = change_me
secret_access_key = change_me
region = us-east-1
endpoint = change_me
```

11. Editar los `"change_me"` en `backup.sh` y ejecutarlo para realizar respaldos
