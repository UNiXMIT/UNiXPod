# status.sh

```bash
#!/bin/bash

# Enable Podman Socket - /run/podman/podman.sock
## systemctl enable --now podman.socket

# Cron
## 0 * * * * /home/support/status.sh health

checkContainerRuntime() {
    containerRuntime=$(which docker 2>/dev/null) ||
        containerRuntime=$(which podman 2>/dev/null) ||
        {
            printf "!!!No docker or podman executable found in your PATH!!!\n\n"
            exit 1
        }
    if [[ $containerRuntime = *"docker"* ]]; then
        containerSock=/var/run/docker.sock
    elif [[ $containerRuntime = *"podman"* ]]; then
        containerSock=/run/podman/podman.sock
    fi
}

listContainers() {
    sudo ${containerRuntime} ps -a --format '{{.Names}}' | while read containerName ; do checkHealth $containerName ; done
}

checkHealth() {
    health=$(sudo curl -s --unix-socket ${containerSock} "http://localhost/containers/${containerName}/json" | jq -r '.State.Health.Status')
    if [[ $health = 'unhealthy' ]]; then
        curl -X POST -F "urls=discord://${WebhookID}/${WebhookToken}?avatar=no" \
                     -F "body=RockyLog: $containerName is $health" \
                     http://localhost:9191/notify > /dev/null 
        /home/support/${containerName}.sh
    fi
}

WebhookID=XXXXXX
WebhookToken=XXXXXX
checkContainerRuntime
if [[ $1 == 'health' ]]; then
    listContainers
elif [[ $1 == 'all' ]]; then
    tput setaf 2; printf '\nName \t Status\n'; tput sgr0
    sudo ${containerRuntime} ps -a --format '{{.Names}} - {{.Status}}'
    printf '\n'
elif [[ $1 == 'stopped' ]]; then
    tput setaf 2; printf '\nName \t Status\n'; tput sgr0
    sudo ${containerRuntime} ps -a --format '{{.Names}} - {{.Status}}' --filter status=exited
    printf '\n'
else
    tput setaf 2; printf '\nName \t Status\n'; tput sgr0
    sudo ${containerRuntime} ps -a --format '{{.Names}} - {{.Status}}' --filter status=running
    printf '\n'
fi
