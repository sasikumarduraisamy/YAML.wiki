asikumar@sasikumar24:~$ minikube docker-env

export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.1012:2376"
export DOCKER_CERT_PATH="/home/sasikumar/.minikube/certs"
export MINIKUBE_ACTIVE_DOCKERD="minikube"

# To point your shell to minikube's docker-daemon, run:
# eval $(minikube -p minikube docker-env)
sasikumar@sasikumar24:~$ 
sasikumar@sasikumar24:~$ eval $(minikube -p minikube docker-env)
sasikumar@sasikumar24:~$ docker images
