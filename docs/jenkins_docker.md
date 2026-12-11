

# Crear contenedor de docker en una red independiente a la de WSL y asignarle una IP fija

docker run -d --name jenkins \
  --network jenkins_net \
  --ip 172.25.0.10 \
  -p 9090:8080 \
  -p 50000:50000 \
  -v <tu_volumen_jenkins>:/var/jenkins_home \
  jenkins/jenkins:2.580.3-lts

# Cambiar el contenedor de jenkins de la red bridge de WSL a la propia de jenkins


docker network connect --ip 172.25.0.10 jenkins_net jenkins
docker network disconnect bridge jenkins


# crear una imagen LInux para conectar los agentes de Jenkings via SSH

FROM python:3.15-alpine

ENV JMETER_VERSION=5.6.3

# Instala OpenSSH, Java (requerido por el agente de Jenkins), Git y Bash, junto con pytest y flask
RUN apk add --no-cache openssh openjdk21-jre-headless git bash && \
    pip install --no-cache-dir --upgrade pip pytest flask flake8 bandit coverage && \
    wget -q -O /tmp/jmeter.tgz "https://dlcdn.apache.org//jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz" && \
    tar -xzf /tmp/jmeter.tgz -C /opt && \
    rm /tmp/jmeter.tgz && \
    ln -s "/opt/apache-jmeter-${JMETER_VERSION}/bin/jmeter" /usr/local/bin/jmeter && \
    ssh-keygen -A && \
    echo "root:unir1234" | chpasswd && \
    sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's/#PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config

WORKDIR /workspace
EXPOSE 22

# Mantiene el servidor SSH en primer plano para que el contenedor no se detenga
CMD ["/usr/sbin/sshd", "-D", "-e"]

## Construir la imagen
docker build -f Dokerfile-linux -t unir_linux_ssh .

## Crear y arrancar el contenedor
docker run -d --name linux_ssh -p 2222:22 unir_linux
docker run -d --name linux_ssh -p 3333:22 unir_linux_2