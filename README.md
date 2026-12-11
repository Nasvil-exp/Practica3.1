# Práctica 3.1 · HTTPS con Let’s Encrypt y Docker Compose

Publiqué mi tienda PrestaShop por HTTPS en una instancia EC2. Reutilicé la tienda y su base de datos. Apache atiende los puertos públicos 80 y 443, y HTTPS-PORTAL se comunica con PrestaShop dentro de Docker. [Enunciado de la práctica](https://josejuansanchez.org/iaw/practica-https-docker/index.html)

## 1. Preparar la instancia y el dominio

En AWS revisé que el grupo de seguridad permitiera SSH (22) desde mi IP y HTTP (80) y HTTPS (443) para la web. Desde mi equipo me conecté por SSH cambiando la clave y la IP por las de la instancia.

~~~bash
ssh -i ~/.ssh/CLAVE.pem ubuntu@IP_PUBLICA
~~~

Ya tenía Docker y Compose instalados. Si empiezo en otra instancia Ubuntu, primero uso el mismo script de instalación y vuelvo a entrar por SSH para aplicar el grupo `docker`.

~~~bash
wget -O ~/install_docker.sh https://gist.githubusercontent.com/josejuansanchez/0c7f9f6e9b8ac8b3681ec75aadacbee4/raw/5f7c2b3abd51eea3b9b7270a9309843ba3db1f9e/install_docker.sh
chmod +x ~/install_docker.sh
sudo ~/install_docker.sh
~~~

~~~bash
sudo apt update
sudo apt install -y git curl dnsutils netcat-openbsd apache2 certbot ca-certificates openssl
git clone https://github.com/Nasvil-exp/Practica3.1.git
cd Practica3.1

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
lsblk -dn -o NAME,SIZE
df -h /
free -h
sudo ss -tulpn | grep -E ':(80|443)\b'
sudo apache2ctl -S
for d in practicahttps.ml "$domain" "www.$domain"; do
  printf '%s\n' "$d"
  dig @1.1.1.1 "$d" A +noall +comments +answer
done
~~~

El dominio del enunciado me dio `NXDOMAIN`. Para la tienda usé el dominio de nip.io que figura en la salida.

![Consultas DNS de la práctica](capturas/02-dns.png)

## 2. Preparar Compose y arrancar los servicios

Guardé mis contraseñas `MYSQL_ROOT_PASSWORD` y `MYSQL_PASSWORD` en `.env`. Si ya tengo la tienda funcionando, conservo ese archivo y las credenciales de la base de datos. En [compose.yaml](compose.yaml) el servidor de base de datos es `mysql`.

~~~bash
cp -n .env.example .env
chmod 600 .env
sed -i "s/^DOMAIN=.*/DOMAIN=$domain/" .env
nano .env
git check-ignore .env

docker --version
docker compose version
docker compose config --quiet
docker compose config --services
docker compose up -d mysql prestashop phpmyadmin
docker compose ps
docker ps
~~~

## 3. Preparar Apache y probar el certificado

Creé el directorio que comparten Apache y HTTPS-PORTAL para el reto HTTP-01. El [host virtual](apache/) deja accesible esa ruta y redirige las demás peticiones a HTTPS. Los archivos del repositorio usan el dominio de mi instancia y los comandos sustituyen ese valor por el dominio que salió en el paso 1.

~~~bash
webroot=/var/www/prestashop-acme
sudo install -d -m 0755 "$webroot/.well-known/acme-challenge"
sudo a2enmod ssl proxy proxy_http
sed "s/${sample//./\\.}/$domain/g" "apache/$sample.conf" \
  | sudo tee "/etc/apache2/sites-available/$domain.conf" >/dev/null
sudo a2ensite "$domain.conf"
sudo apache2ctl configtest && sudo systemctl reload apache2

HTTPS_STAGE=staging docker compose up -d --no-deps https-portal
docker compose ps
docker compose exec -T https-portal printenv STAGE
docker compose logs --no-color --tail=50 https-portal
openssl s_client -connect 127.0.0.1:18443 -servername "$domain" </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer
curl -k -I --resolve "$domain:18443:127.0.0.1" "https://$domain:18443/"
~~~

Esperé a que se emitiera el certificado y comprobé que el emisor indicaba `STAGING`. Usé `-k` para esa prueba local.

![Emisión del certificado de pruebas](capturas/04-staging.png)

## 4. Pasar a producción

Cambié HTTPS-PORTAL a producción y comprobé que el certificado del contenedor era válido. Apache usa su propio certificado para el dominio público. En una instancia nueva, Certbot pide un correo de contacto en el paso de emisión.

~~~bash
HTTPS_STAGE=production docker compose up -d --no-deps https-portal
docker compose logs --tail=30 https-portal
docker compose exec -T https-portal printenv STAGE
curl -I --resolve "$domain:18443:127.0.0.1" "https://$domain:18443/"
sudo certbot certonly --webroot -w "$webroot" -d "$domain" --keep-until-expiring

sed "s/${sample//./\\.}/$domain/g" "apache/$sample-ssl.conf" \
  | sudo tee "/etc/apache2/sites-available/$domain-ssl.conf" >/dev/null
sudo a2ensite "$domain-ssl.conf"
sudo apache2ctl configtest && sudo systemctl reload apache2
~~~

Para una tienda nueva, abro `https://DOMINIO/install/` y completo el asistente con el servidor `mysql` y la base, el usuario y la contraseña de `.env`. Si el asistente pide retirar el instalador al terminar, puedo moverlo fuera del directorio web con `docker compose exec -u root prestashop mv /var/www/html/install /tmp/prestashop-install`. En el panel de PrestaShop se puede activar SSL para toda la tienda. [Instalación de PrestaShop con Docker](https://devdocs.prestashop-project.org/8/basics/installation/environments/docker/)

## 5. Comprobar el acceso y la renovación

Dejé un script para que Certbot recargue Apache al renovar el certificado público de este dominio.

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

for port in 22 80 443; do nc -zvw 4 "$ip" "$port"; done
docker compose ps
curl -I "http://$domain/"
curl -I "https://$domain/"
openssl s_client -connect "$domain:443" -servername "$domain" </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer -dates
sudo certbot renew --dry-run --cert-name "$domain"
systemctl is-active apache2 certbot.timer
~~~

Comprobé el `301` por HTTP y el `200` por HTTPS. Como compartía la EC2 con la 1.6, también comprobé WordPress con `curl -I "https://practica16.${ip//./-}.nip.io/"`.

![Tienda publicada por HTTPS](capturas/06-tienda.png)

<details>
<summary>Comandos de diagnóstico que usé</summary>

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

Si el contenedor conserva una configuración anterior, lo recreo con el modo que esté probando. Por ejemplo, en producción ejecuté `HTTPS_STAGE=production docker compose up -d --force-recreate --no-deps https-portal`.

</details>
