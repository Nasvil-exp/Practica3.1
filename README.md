# Práctica 3.1 — HTTPS con Let’s Encrypt, Docker y Docker Compose

- **Repositorio de entrega** — [Nasvil-exp/Practica3.1](https://github.com/Nasvil-exp/Practica3.1)
- **Tienda publicada** — [PrestaShop · Gusilu](https://prestashop.34-206-165-128.nip.io/)
- **Enunciado** — [HTTPS con Let’s Encrypt, Docker y Docker Compose](https://josejuansanchez.org/iaw/practica-https-docker/index.html)

Las capturas de comandos se tomaron en la terminal integrada de Visual Studio Code y se recortaron al área de la terminal. La captura de staging muestra el registro guardado durante la emisión de pruebas. La última captura muestra la tienda en el navegador.

## 1. Instancia EC2 y puertos

Se reutilizó la instancia EC2 de las prácticas anteriores. Los metadatos de AWS indicaron que es una `t3.large` en `us-east-1`, con el grupo de seguridad `launch-wizard-1`. El disco tiene 30 GB. Se comprobó la conexión a la IP pública por los puertos TCP 22 (SSH), 80 (HTTP) y 443 (HTTPS). La captura muestra la comprobación desde la instancia, sin cambios en las reglas de AWS.

![Metadatos de EC2, tamaño del disco y comprobación de los puertos](capturas/01-ec2.png)

## 2. IP pública

Se consultó `public-ipv4` mediante IMDSv2. La dirección obtenida, `34.206.165.128`, es la que se incorporó al nombre público de PrestaShop. El resultado aparece en la captura anterior junto con el tipo y la región de la instancia.

## 3. Nombre de dominio

Se eligió `prestashop.34-206-165-128.nip.io`. El dominio `practicahttps.ml` del ejemplo devuelve `NXDOMAIN`. El servicio gratuito nip.io publica respuestas DNS a partir de la dirección incluida en el nombre y está disponible sin alta ni registro manual. [Documentación de nip.io](https://nip.io/)

## 4. Comprobación de DNS

Con `dig` y el resolvedor público `1.1.1.1` se comprobó que el nombre de la tienda y su variante con `www` devuelven un registro A con la IP de la instancia. nip.io genera ambas respuestas. La URL canónica publicada con HTTPS es la que empieza por `prestashop.`.

![Consulta DNS del dominio de ejemplo y de las dos variantes de nip.io](capturas/02-dns.png)

## 5. Docker y Docker Compose

Docker ya estaba instalado en la instancia. Se verificaron las versiones de Docker Engine y Compose, la validez del YAML y los cuatro servicios definidos. La configuración efectiva usa las credenciales privadas de `.env`. El repositorio incluye [una plantilla](.env.example) para una instalación nueva.

![Versiones de Docker, validación del YAML y servicios de Compose](capturas/03-docker.png)

## 6. Configuración y puesta en producción

El [archivo compose.yaml](compose.yaml) define los servicios y sus conexiones.

| Servicio | Configuración |
| --- | --- |
| `mysql` | MySQL 9.1 en la red privada `backend-network`. Persiste los datos en `mysql_data` y acepta conexiones dentro de Docker. |
| `prestashop` | PrestaShop 8 usa `mysql` como servidor de base de datos y sirve la tienda en la red `frontend-network`. Conserva los archivos en `prestashop_data`. El puerto local `18081` permite acceso directo desde el servidor. |
| `phpmyadmin` | phpMyAdmin 5.2.1 conserva el puerto `8080` de la práctica. |
| `https-portal` | `steveltn/https-portal:1` reenvía el dominio a `http://prestashop:80`. Publica HTTP y HTTPS en `127.0.0.1:18080` y `127.0.0.1:18443`. Conserva sus certificados en `https_portal_data` y escribe los retos HTTP-01 en el directorio compartido con Apache. |

Apache comparte los puertos públicos 80 y 443 entre varios dominios. Se configuraron los [hosts virtuales de PrestaShop](apache/) para que Apache sirva los retos HTTP-01 por el puerto 80, redirija el resto de las solicitudes HTTP a HTTPS y entregue las peticiones HTTPS al contenedor. El tráfico de la tienda sigue esta ruta.

```text
Navegador → Apache público :443 → HTTPS-PORTAL :18443 → PrestaShop :80
```

Apache usa el certificado público de Let’s Encrypt que ya gestionaba Certbot para PrestaShop. HTTPS-PORTAL obtuvo su propio certificado de Let’s Encrypt para el tramo interno, y Apache verifica su cadena y su nombre de dominio. Los dos clientes gestionan sus renovaciones y comparten el directorio de retos HTTP-01. Certbot tiene un gancho de despliegue que recarga Apache cuando se renueva el certificado público de la tienda.

### Certificado de pruebas

Se arrancó solo el proxy en modo `staging` y se comprobó con OpenSSL el emisor del certificado. La petición local de prueba usó `curl -k` porque el emisor de staging carece de confianza pública. Durante esta prueba Apache seguía sirviendo la tienda con su configuración anterior y su certificado público.

```bash
HTTPS_STAGE=staging docker compose up -d --no-deps https-portal
docker compose logs https-portal
```

![Emisión de pruebas de Let’s Encrypt y respuesta de la tienda a través del proxy](capturas/04-staging.png)

### Certificado de producción

Se cambió a `production` y se verificó la conexión al proxy con la validación TLS de curl activa. Después se aplicó el host virtual HTTPS de PrestaShop con `apache2ctl configtest` y se recargó Apache. Se conservó la instalación existente de la tienda, su base de datos y sus volúmenes. Los archivos de WordPress y su host virtual quedaron fuera de la intervención.

```bash
HTTPS_STAGE=production docker compose up -d --no-deps https-portal
docker compose ps
sudo apache2ctl configtest
sudo systemctl reload apache2
```

La verificación final confirmó la redirección `301` de HTTP a HTTPS y una respuesta `200` de los dos sitios en sus respectivos dominios.

![Estado de los servicios, emisión de producción y comprobación de PrestaShop y WordPress](capturas/05-produccion.png)

También se ejecutó `sudo certbot renew --dry-run --cert-name prestashop.34-206-165-128.nip.io`. La simulación de renovación del certificado público de PrestaShop terminó correctamente.

### Resultado en el navegador

![Portada pública de la tienda Gusilu cargada en Chrome](capturas/06-tienda.png)
