# Installation of Docker ERPNext CustomApps
# Let's get Start

**Configure A records:**
* Add A record for portainer.excelbd.com pointing the public IP
* Add A record for traefik.excelbd.com pointing the public IP
* Add A record for erp.com pointing the public IP
* Add A record for rma.excelbd.com pointing the public IP
* Add A record for warranty.excelbd.com pointing the public IP

**Install Ubuntu Server with Docker Swarm Mode**

```
//Use root user 
sudo su
apt update && apt upgrade -y
apt install openssh-server
ufw allow ssh
systemctl status ssh
init 6
```
**Starting the docker swarm installation**
```
export USE_HOSTNAME=docker.excelbd.com
echo $USE_HOSTNAME > /etc/hostname
hostname -F /etc/hostname
apt update && apt upgrade -y
apt install curl
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
rm get-docker.sh
docker swarm init
docker ps
//Post-installation steps for Linux: Manage Docker as a non-root user
sudo groupadd docker
sudo usermod -aG docker $USER
//Log out and log back in so that your group membership is re-evaluated.
```
**Traefik Proxy with HTTPS**
```
docker network create --driver=overlay traefik-public
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add traefik-public.traefik-public-certificates=true $NODE_ID
export EMAIL=admin@example.com
export DOMAIN=traefik.excelbd.com
export USERNAME=admin
//AVOID all sorts of characters [~!@#$%, etc.] as a pass
export PASSWORD=Admin123
export HASHED_PASSWORD=$(openssl passwd -apr1 $PASSWORD)
//Deploy the stack
curl -L dockerswarm.rocks/traefik-host.yml -o traefik-host.yml
docker stack deploy -c traefik-host.yml traefik
docker stack ps traefik
```

**Portainer web user interface**
```
export DOMAIN=portainer.excelbd.com 
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add portainer.portainer-data=true $NODE_ID
//Create the Docker Compose file
curl -L dockerswarm.rocks/portainer.yml -o portainer.yml
//Deploy the stack
// to update/install the portainer to the community edition, edit the yaml and change portainer image tag to portainer/portainer-ce and deploy the stack.
docker stack deploy -c portainer.yml portainer
docker stack ps portainer
```

# Login to portainer\[setup password\]. Follow the rest of the steps using Portainer console.

**Deploy MariaDB Replication**

Stacks > Add Stacks > `frappe-mariadb`







