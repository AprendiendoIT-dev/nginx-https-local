## Generate Localhost SSL Certificate

### Run the following command to generate a self-signed SSL certificate for localhost:
#### EJECUTA EN GIT BASH (Windows)

MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/localhost.key \
  -out certs/localhost.crt \
  -subj "//C=MX/ST=Puebla/L=Local/O=DevLab/OU=IT/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"