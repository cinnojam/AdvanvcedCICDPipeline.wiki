# GoCD Installation and Configuration Notes
## Install
### Server
* See full [GoCD server running on docker](https://hub.docker.com/r/gocd/gocd-server/) instructions
1. docker pull gocd/gocd-server:v18.6.0
2. docker run -d -p8153:8153 -p8154:8154 gocd/gocd-server:v18.6.0
### Agent
* See full [GoCD agent running on docker](https://hub.docker.com/r/gocd/gocd-agent-alpine-3.5/) instructions
1. docker pull gocd/gocd-agent-alpine-3.5:v18.6.0
2. docker run -d -e GO_SERVER_URL=https://localhost:8154/go gocd/gocd-agent-alpine-3.5:v18.6.0