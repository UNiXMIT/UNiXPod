# Ollama
### Pull and Run container
```
podman pull ollama/ollama
podman run -d --name ollama \
-v /home/support/ollama:/root/.ollama \
-p 11434:11434 \
--health-cmd="ollama list" \
--health-interval=30s \
--health-timeout=10s \
--health-retries=3 \
--health-start-period=30s \
--replace ollama/ollama
```

### Run model
Non-Interactive:  
```
podman exec ollama ollama run llama3
```
Interactive:
```
podman exec -it ollama ollama run llama3
```
More Ollama Models - https://ollama.com/library  

### List Models
```
podman exec ollama ollama list
```

### Remove Model
```
podman exec ollama ollama rm llama3:latest
```

### Remove your container
```
podman stop ollama
podman rm ollama
```

### Source
https://hub.docker.com/r/ollama/ollama
https://github.com/ollama/ollama