# run.sh

```bash
#!/bin/bash

containerName=XXXXXX
containerRepo=XXX/XXX
runOptions=(
-v /home/support/XXXXXX:/XXXXXX
## id $user
# -e PUID=XXXX -e PGID=XXX
# --dns 1.1.1.1
# --dns 1.0.0.1
-p 3000:3000
# --network XXXXXX
--restart always
--health-cmd "curl -sf http://127.0.0.1:3000/health || exit 1"
--health-interval 1m
--health-timeout 2s
--health-retries 5
--health-start-period 1m
)

checkContainerRuntime() {
    printf "Checking Container Runtime...\n\n"
    containerRuntime=$(which docker 2>/dev/null) ||
        containerRuntime=$(which podman 2>/dev/null) ||
        {
            printf "!!!No docker or podman executable found in your PATH!!!\n\n"
            exit 1
        }
    printf "Using Container Runtime - ${containerRuntime}\n\n"
}

updateContainer() {
    printf "Updating Container...\n\n"
    sudo ${containerRuntime} pull ${containerRepo}:${tag}
}

buildContainer() {
    printf "Building Container...\n\n"
    # curl -o $(dirname "$0")/XXXXXX/Dockerfile https://raw.githubusercontent.com/UNiXMIT/XXXXXX/main/Dockerfile
    # sed -i "s/CHANGEME/$tag/g" $(dirname "$0")/XXXXXX/Dockerfile
    # sudo ${containerRuntime} build --no-cache --tag ${containerRepo} -f $(dirname "$0")/XXXXXX/Dockerfile
    sudo ${containerRuntime} build --tag ${containerRepo} -f $(dirname "$0")/XXXXXX/Dockerfile
}

startNetwork() {
    sudo ${containerRuntime} network exists ${containerName} || sudo ${containerRuntime} network create ${containerName}
}

startContainer() {
    printf "Starting Container...\n\n"
    sudo ${containerRuntime} run -d --name ${containerName} "${runOptions[@]}" --replace ${containerRepo}:${tag} 
}

tag=$2
if [ -z "$tag" ]; then
    tag=latest
fi
checkContainerRuntime
if [[ $1 == 'update' ]]; then
    updateContainer
fi
# buildContainer
# startNetwork
startContainer
```