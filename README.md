# Práctica 3.1 · PrestaShop con HTTPS y Docker Compose

Publiqué mi tienda PrestaShop en EC2. Apache recibe el tráfico público y HTTPS-PORTAL se comunica con la tienda dentro de Docker. [Enunciado de la práctica](https://josejuansanchez.org/iaw/practica-https-docker/index.html)

## 1. Conectarme a EC2 y preparar el repositorio

En AWS comprobé que el grupo de seguridad permitía SSH (22) desde mi IP y HTTP (80) y HTTPS (443) para la web.

En **Visual Studio Code**, abro **Terminal → New Terminal**. Si aparece `PS>`, entro por SSH desde esa terminal integrada.

~~~powershell
ssh Docker-Despliegue
~~~

Si todavía no tengo el alias, abro PowerShell en la carpeta de la clave y uso `ssh -i .\vockey.pem ubuntu@IP_PUBLICA`. Sustituyo `IP_PUBLICA` por la IP de mi EC2. Si ya estoy en una ventana **SSH: Docker-Despliegue**, empiezo directamente con los bloques de Ubuntu.

**A partir de aquí, todos los bloques Bash van en la terminal integrada de VS Code, dentro de Ubuntu.** Mantengo la misma sesión para conservar variables como `$ip` y `$domain`.

<details>
<summary>En EC2 · Instalar Docker y Compose si faltan</summary>

En mi instancia ya los tenía instalados. Si uso una instancia nueva, ejecuto este bloque y vuelvo a conectarme por SSH para aplicar el grupo `docker`.

~~~bash
sudo apt update
sudo apt install -y wget ca-certificates
wget -O ~/install_docker.sh https://gist.githubusercontent.com/josejuansanchez/0c7f9f6e9b8ac8b3681ec75aadacbee4/raw/5f7c2b3abd51eea3b9b7270a9309843ba3db1f9e/install_docker.sh
chmod +x ~/install_docker.sh
sudo ~/install_docker.sh
~~~

Después cierro esa sesión con `exit`, vuelvo a conectar desde VS Code y compruebo `docker compose version`.

</details>

**En EC2 ·** Instalo las herramientas y entro en el repositorio.

~~~bash
sudo apt update
sudo apt install -y git curl dnsutils netcat-openbsd apache2 certbot ca-certificates openssl nano
if [ ! -d "$HOME/Practica3.1/.git" ]; then
  git clone https://github.com/Nasvil-exp/Practica3.1.git "$HOME/Practica3.1"
fi
cd "$HOME/Practica3.1"
pwd
~~~

![Comprobación de la instancia EC2 desde la terminal integrada](capturas/01-ec2.png)

## 2. Obtener la IP y comprobar el dominio

**Datos de EC2 ·** Consulto el tamaño de la instancia, la región y el grupo de seguridad. Guardo la IP pública en `$ip` y el dominio de la tienda en `$domain`.

~~~bash
imds=http://169.254.169.254/latest
token=$(curl -fsS -X PUT "$imds/api/token" -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
for field in instance-type placement/region security-groups; do
  printf '%s: ' "$field"
  curl -fsS -H "X-aws-ec2-metadata-token: $token" "$imds/meta-data/$field"
  printf '\n'
done
ip=$(curl -fsS -H "X-aws-ec2-metadata-token: $token" "$imds/meta-data/public-ipv4")
domain=prestashop.${ip//./-}.nip.io
sample=prestashop.34-206-165-128.nip.io
printf 'IP: %s\nDominio: %s\n' "$ip" "$domain"
~~~

**DNS ·** Comparo el dominio del enunciado con el de nip.io. En mi práctica el primero dio `NXDOMAIN` y el de la tienda devolvió la IP de EC2.

~~~bash
for d in practicahttps.ml "$domain" "www.$domain"; do
  printf '%s\n' "$d"
  dig @1.1.1.1 "$d" A +noall +comments +answer
done
~~~

![Consultas DNS de la práctica](capturas/02-dns.png)

## 3. Configurar Compose y arrancar la tienda

**Credenciales ·** En `nano` relleno `MYSQL_ROOT_PASSWORD` y `MYSQL_PASSWORD`. Si la tienda ya está instalada, conservo las credenciales existentes. Guardo con `Ctrl+O`, `Enter` y `Ctrl+X`.

~~~bash
test -f .env || cp .env.example .env
chmod 600 .env
sed -i "s/^DOMAIN=.*/DOMAIN=$domain/" .env
nano .env
git check-ignore .env
~~~

**Versiones y configuración ·** Compruebo Docker, Compose y los servicios definidos en [compose.yaml](compose.yaml).

~~~bash
docker --version
docker compose version
docker compose config --quiet
docker compose config --services
~~~

**Primer arranque ·** Inicio MySQL, PrestaShop y phpMyAdmin. Dejo HTTPS-PORTAL para el paso del certificado.

~~~bash
docker compose up -d mysql prestashop phpmyadmin
docker compose ps
docker ps
~~~

![Versiones de Docker y Compose y servicios de PrestaShop](capturas/03-docker.png)

## 4. Preparar Apache y probar HTTPS-PORTAL

**Apache por HTTP ·** Creo el directorio del reto HTTP-01 y activo el [sitio HTTP](apache/). El comando `sed` adapta el dominio del archivo al de mi instancia.

~~~bash
webroot=/var/www/prestashop-acme
sudo install -d -m 0755 "$webroot/.well-known/acme-challenge"
sudo a2enmod ssl proxy proxy_http
sed "s/${sample//./\\.}/$domain/g" "apache/$sample.conf" \
  | sudo tee "/etc/apache2/sites-available/$domain.conf" >/dev/null
sudo a2ensite "$domain.conf"
sudo apache2ctl configtest && sudo systemctl reload apache2
~~~

**Arrancar en pruebas ·** Inicio HTTPS-PORTAL en modo `staging` y reviso su estado y los registros. Espero a que el registro confirme la emisión.

~~~bash
HTTPS_STAGE=staging docker compose up -d --no-deps https-portal
docker compose ps
docker compose exec -T https-portal printenv STAGE
docker compose logs --no-color --tail=50 https-portal
~~~

**Comprobar el certificado de pruebas ·** Consulto el emisor en el puerto local `18443`. Uso `curl -k` en esta comprobación de `staging`.

~~~bash
openssl s_client -connect 127.0.0.1:18443 -servername "$domain" </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer
curl -k -I --resolve "$domain:18443:127.0.0.1" "https://$domain:18443/"
~~~

![Registro de la emisión en staging consultado desde la terminal](capturas/04-staging.png)

## 5. Activar HTTPS de producción

**Certificado del contenedor ·** Cambio HTTPS-PORTAL a `production`. Espero a que termine la emisión y compruebo el puerto local con la validación TLS activada.

~~~bash
HTTPS_STAGE=production docker compose up -d --no-deps https-portal
docker compose logs --tail=30 https-portal
docker compose exec -T https-portal printenv STAGE
curl -I --resolve "$domain:18443:127.0.0.1" "https://$domain:18443/"
~~~

**Certificado público de Apache ·** Pido a Certbot el certificado del dominio. En una instancia nueva, Certbot me pide un correo de contacto.

~~~bash
sudo certbot certonly --webroot -w "$webroot" -d "$domain" --keep-until-expiring
~~~

**Apache por HTTPS ·** Activo el sitio del puerto 443, valido la configuración y recargo Apache.

~~~bash
sed "s/${sample//./\\.}/$domain/g" "apache/$sample-ssl.conf" \
  | sudo tee "/etc/apache2/sites-available/$domain-ssl.conf" >/dev/null
sudo a2ensite "$domain-ssl.conf"
sudo apache2ctl configtest && sudo systemctl reload apache2
~~~

<details>
<summary>Solo en una tienda nueva · Completar el asistente de PrestaShop</summary>

Abro `https://DOMINIO/install/` y uso el servidor de base de datos `mysql` con la base, el usuario y la contraseña de `.env`. Sustituyo `DOMINIO` por el valor de `$domain` del paso 2. Si el asistente pide retirar el instalador al terminar, lo muevo fuera del directorio web. En el panel puedo activar SSL para toda la tienda. [Instalación de PrestaShop con Docker](https://devdocs.prestashop-project.org/8/basics/installation/environments/docker/)

~~~bash
docker compose exec -u root prestashop mv /var/www/html/install /tmp/prestashop-install
~~~

</details>

![Configuración de Compose, resolución DNS y sitios de Apache en la terminal integrada de VS Code](capturas/dominio-y-apache-31.png)

## 6. Comprobar la tienda y la renovación

**Acceso público ·** Compruebo el estado de los contenedores, el `301` de HTTP y el `200` por HTTPS. Con OpenSSL veo el emisor y las fechas del certificado público.

~~~bash
docker compose ps
curl -I "http://$domain/"
curl -I "https://$domain/"
openssl s_client -connect "$domain:443" -servername "$domain" </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer -dates
~~~

**Recarga tras renovar ·** Dejo un script para que Certbot recargue Apache cuando renueve el certificado de este dominio.

~~~bash
hook=/etc/letsencrypt/renewal-hooks/deploy/reload-prestashop-apache
sudo install -d -m 0755 /etc/letsencrypt/renewal-hooks/deploy
sudo tee "$hook" >/dev/null <<EOF
#!/bin/sh
case "\$RENEWED_LINEAGE" in
    /etc/letsencrypt/live/$domain) systemctl reload apache2 ;;
esac
EOF
sudo chmod 0755 "$hook"
sudo sh -n "$hook"
sudo systemctl enable --now certbot.timer
~~~

**Probar la renovación ·** Simulo la renovación y compruebo el temporizador de Certbot.

~~~bash
sudo certbot renew --dry-run --cert-name "$domain"
systemctl is-active apache2 certbot.timer
~~~

![Comprobación de producción desde la terminal](capturas/05-produccion.png)
![Tienda publicada por HTTPS](capturas/06-tienda.png)

<details>
<summary>Diagnóstico opcional desde la terminal de VS Code</summary>

**Instancia y puertos ·** Reviso disco, memoria, puertos publicados y sitios de Apache.

~~~bash
lsblk -dn -o NAME,SIZE
df -h /
free -h
sudo ss -tulpn | grep -E ':(80|443)\b'
sudo apache2ctl -S
~~~

**Conexión a los puertos públicos ·** Pruebo SSH, HTTP y HTTPS desde EC2.

~~~bash
for port in 22 80 443; do nc -zvw 4 "$ip" "$port"; done
~~~

**DNS, redes y registros ·** Consulto la IP que devuelve DNS, el destino de HTTPS-PORTAL, los contenedores conectados y los errores.

~~~bash
getent ahostsv4 "$domain"
curl -4 -s https://checkip.amazonaws.com
docker compose config | grep -A 2 'DOMAINS:'
docker network inspect practica31_frontend-network \
  --format '{{range .Containers}}{{println .Name}}{{end}}'
docker inspect "$(docker compose ps -q https-portal)" --format '{{json .NetworkSettings.Networks}}'
docker compose logs --tail=80 https-portal
sudo tail -n 28 /var/log/apache2/error.log
~~~

**Recrear HTTPS-PORTAL ·** Si el contenedor conserva una configuración anterior, lo recreo con el modo que esté probando. Este ejemplo usa producción.

~~~bash
HTTPS_STAGE=production docker compose up -d --force-recreate --no-deps https-portal
~~~

**Otra web en la misma EC2 ·** Compruebo que el WordPress de la 1.6 sigue accesible si también lo tengo desplegado.

~~~bash
curl -I "https://practica16.${ip//./-}.nip.io/"
~~~

</details>
