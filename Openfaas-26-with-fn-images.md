﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿﻿# Building OpenFaas

#### Install GO
```bash
export work_dir=/home
apt update && apt install -y make curl
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/build_go.sh
bash build_go.sh -v 1.10.4
mkdir $work_dir/go && export GOPATH=$work_dir/go
```
## Build gateway 0.13.4
```bash
go get github.com/openfaas/faas/gateway
cd $work_dir/go/src/github.com/openfaas/faas/gateway
git checkout tags/0.13.4
```

#### Create Dockerfile named Dockerfile.gate-s390x with following contents:
```bash
FROM s390x/golang:1.10.4 as build
WORKDIR /go/src/github.com/openfaas/faas/gateway

#RUN curl -sL https://github.com/alexellis/license-check/releases/download/0.1/license-check > /usr/bin/license-check && chmod +x /usr/bin/license-check

COPY vendor         vendor

COPY handlers       handlers
COPY metrics        metrics
COPY requests       requests
COPY tests          tests

COPY types          types
COPY queue          queue
COPY plugin         plugin
COPY version        version
COPY scaling        scaling
COPY server.go      .

#Run a gofmt and exclude all vendored code.
#RUN license-check -path ./ --verbose=false \
RUN GOARCH=s390x CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o gateway .

FROM s390x/alpine:3.8

RUN addgroup -S app \
    && adduser -S -g app app

WORKDIR /home/app

EXPOSE 8080
EXPOSE 8082
ENV http_proxy      ""
ENV https_proxy     ""

COPY --from=build /go/src/github.com/openfaas/faas/gateway/gateway    .
COPY assets     assets

RUN chown -R app:app ./

USER app

RUN sed -ie s/store.json/store-s390x.json/g /home/app/assets/script/funcstore.js

CMD ["./gateway"]
```

#### Build gateway image
```bash
docker build -f Dockerfile.gate-s390x -t openfaas/gateway:0.13.4-s390x .
```

## Build faas-swarm 0.6.2
```bash
cd $work_dir
git clone https://github.com/openfaas/faas-swarm
cd faas-swarm/
git checkout 0.6.2
```
#### Create Dockerfile named Dockerfile.s390x with following contents:
```bash
FROM s390x/golang:1.10.4 as build

RUN mkdir -p /go/src/github.com/openfaas/faas-swarm/

WORKDIR /go/src/github.com/openfaas/faas-swarm

COPY . .

#RUN curl -sL https://github.com/alexellis/license-check/releases/download/0.2.2/license-check > /usr/bin/license-check \
#    && chmod +x /usr/bin/license-check
#RUN license-check -path ./ --verbose=false "Alex Ellis" "OpenFaaS Author(s)"

RUN gofmt -l -d $(find . -type f -name '*.go' -not -path "./vendor/*") \
    && go test $(go list ./... | grep -v /vendor/) -cover \
    && VERSION=$(git describe --all --exact-match `git rev-parse HEAD` | grep tags | sed 's/tags\///') \
    && GIT_COMMIT=$(git rev-list -1 HEAD) \
    && GOARCH=s390x CGO_ENABLED=0 GOOS=linux go build --ldflags "-s -w \
    -X github.com/openfaas/faas-swarm/version.GitCommit=${GIT_COMMIT}\
    -X github.com/openfaas/faas-swarm/version.Version=${VERSION}" \
    -a -installsuffix cgo -o faas-swarm .

# Release stage
FROM s390x/alpine:3.8

LABEL org.label-schema.license="MIT" \
      org.label-schema.vcs-url="https://github.com/openfaas/faas-swarm" \
      org.label-schema.vcs-type="Git" \
      org.label-schema.name="openfaas/faas-swarm" \
      org.label-schema.vendor="openfaas" \
      org.label-schema.docker.schema-version="1.0"

RUN apk --no-cache add ca-certificates

WORKDIR /root/

EXPOSE 8080

ENV http_proxy      ""
ENV https_proxy     ""

COPY --from=build /go/src/github.com/openfaas/faas-swarm/faas-swarm    .

CMD ["./faas-swarm"]
```

#### Build the faas-swarm image
```bash
docker build -f Dockerfile.s390x -t openfaas/faas-swarm:0.6.2-s390x .
```

## Build prometheus 2.7.1 
```bash 
cd $work_dir/go/src/github.com
mkdir -p Prometheus && cd Prometheus
wget https://raw.githubusercontent.com/linux-on-ibm-z/dockerfile-examples/master/Prometheus/Dockerfile
```
### Add following to the Dockerfile
```bash 
--- Dockerfile  2019-06-07 06:59:06.372589452 +0000
+++ Dockerfile.prom-s390x       2019-06-03 13:15:24.893720284 +0000
@@ -54,5 +54,5 @@
 #Export port
 EXPOSE 9090
 VOLUME [ "/prometheus" ]
-
+ENTRYPOINT [ "/prometheus/prometheus" ]
 CMD prometheus --config.file=/etc/prometheus/prometheus.yml --web.console.libraries=/etc/prometheus/console_libraries --web.console.templates=/etc/prometheus/consoles
```

#### Build prometheus image
```bash
docker build -f Dockerfile -t prom/prometheus:v2.7.1-s390x .
```



## Build queue-worker 0.7.2   
```bash
go get github.com/openfaas/nats-queue-worker 
cd $GOPATH/src/github.com/openfaas/nats-queue-worker
git checkout 0.7.2
docker build -f Dockerfile -t openfaas/queue-worker:0.7.2-s390x .
```


## Build prom-alertmanager 0.16.2
```bash
go get github.com/prometheus/alertmanager
cd $GOPATH/src/github.com/prometheus/alertmanager
git checkout v0.16.2

cat > Dockerfile.s390x <<EOF
FROM        s390x/golang:1.11.4
MAINTAINER  The Prometheus Authors <prometheus-developers@googlegroups.com>

WORKDIR /go/src/github.com/prometheus/alertmanager
COPY    . /go/src/github.com/prometheus/alertmanager

RUN apt-get install make \
    && make build \
    && cp alertmanager /bin/ \
    && mkdir -p /etc/alertmanager/template \
    && mv ./doc/examples/simple.yml /etc/alertmanager/config.yml \
    && rm -rf /go

EXPOSE     9093
VOLUME     [ "/alertmanager" ]
WORKDIR    /alertmanager
ENTRYPOINT [ "/bin/alertmanager" ]
CMD        [ "-config.file=/etc/alertmanager/config.yml", \
             "-storage.path=/alertmanager" ]
EOF

docker build -f Dockerfile.s390x -t prom/alertmanager:v0.16.2-s390x .

```

## Build nats-streaming-server 0.11.2

```bash
go get github.com/nats-io/nats-streaming-server
cd $GOPATH/src/github.com/nats-io/nats-streaming-server
git checkout v0.11.2
sed -i '/window/a RUN CGO_ENABLED=0 GOOS=linux   GOARCH=s390x go build -v -a -tags netgo -installsuffix netgo -ldflags "-s -w -X github.com/nats-io/nats-streaming-server/version.GITCOMMIT=`git rev-parse --short HEAD`" -o pkg/linux-s390x/nats-streaming-server && cp pkg/linux-s390x/nats-streaming-server /' Dockerfile

docker build -f Dockerfile -t nats-streaming:0.11.2-s390x .
```


### Editing the docker-compose.yml file for s390x.

```bash
cd $work_dir/go/src/github.com/openfaas/faas/
```
* copy docker-compose.arm64.yml to docker-compose.s390x.yml
```bash 
cp docker-compose.arm64.yml docker-compose.s390x.yml
```
#### Change images names in docker-compose file.
```bash 
--- docker-compose.arm64.yml    2019-06-03 13:06:49.041530058 +0000
+++ docker-compose.s390x.yml    2019-06-04 11:54:54.934208497 +0000
@@ -3,7 +3,7 @@
     gateway:
         ports:
             - 8080:8080
-        image: openfaas/gateway:0.11.0-arm64
+        image: openfaas/gateway:0.13.4-s390x
         networks:
             - functions
         environment:
@@ -43,7 +43,7 @@
     faas-swarm:
         volumes:
             - "/var/run/docker.sock:/var/run/docker.sock"
-        image:  openfaas/faas-swarm:0.6.1-arm64
+        image:  openfaas/faas-swarm:0.6.2-s390x
         networks:
             - functions
         environment:
@@ -74,7 +74,7 @@
             - basic-auth-password

     nats:
-        image: nats-streaming:0.11.2
+        image: nats-streaming:0.11.2-s390x
         # Uncomment the following port mappings if you wish to expose the
         # NATS client and/or management ports you must also add `-m 8222` to the command
         # ports:
@@ -94,7 +94,7 @@
                     - 'node.platform.os == linux'

     queue-worker:
-        image: openfaas/queue-worker:0.6.0-arm64
+        image: openfaas/queue-worker:0.7.2-s390x
         networks:
             - functions
         environment:
@@ -125,7 +125,7 @@
     # Start monitoring

     prometheus:
-        image: functions/prometheus:2.7.0-arm64
+        image: prom/prometheus:v2.7.1-s390x
         environment:
             no_proxy: "gateway"
         configs:
@@ -152,7 +152,7 @@
                     memory: 200M

     alertmanager:
-        image: functions/alertmanager:0.15.0-arm64
+        image: prom/alertmanager:v0.16.2-s390x
         environment:
             no_proxy: "gateway"
         command:
@@ -201,3 +201,4 @@
         external: true
     basic-auth-password:
         external: true
+
```
### Editing the deploy_stack.sh file for s390x.
cd $work_dir/go/src/github.com/openfaas/faas/

#### Add following to deploy_stack.sh
```bash
--- deploy_stack.sh     2019-06-07 07:12:51.452619463 +0000
+++ deploy_stack.s390x.sh       2019-06-07 07:21:24.582619463 +0000
@@ -60,6 +60,9 @@
 "aarch64") echo "Deploying OpenFaaS core services for ARM64"
           composefile="docker-compose.arm64.yml"
           ;;
+"s390x") echo "Deploying OpenFaaS core services for s390x"
+          composefile="docker-compose.s390x.yml"
+          ;;
 *) echo "Deploying OpenFaaS core services"
    composefile="docker-compose.yml"
    ;;
```

## Deployment guide
* Initialize Swarm mode
```bash
docker swarm init
```
* Deploy the stack
```bash 
cd $work_dir/go/src/github.com/openfaas/faas/
./deploy_stack.sh
```
* NOTE: Please make a note of the password which will be used to login using faas-cli.

* Check if the services are up and showing 1/1 for each:
```bash
docker service ls
```
* If you haven't set an $OPENFAAS_URL then the default is normally: http://127.0.0.1:8080.


## Build faas-CLI
```bash
cd $work_dir/go/src/github.com/openfaas
go get github.com/openfaas/faas-cli && cd faas-cli/
git checkout 0.8.14
GOARCH=s390x CGO_ENABLED=0 GOOS=linux go build --ldflags "-s -w \
   -X github.com/openfaas/faas-cli/version.GitCommit=${GIT_COMMIT} \
   -X github.com/openfaas/faas-cli/version.Version=${VERSION}" \
   -a -installsuffix cgo -o faas-cli
```

Use the password which was generated after executing deploy_stack.sh

```bash
./faas-cli login --password <password>
```   
## Build Watchdog
```bash
go get github.com/openfaas/faas/watchdog
cd $work_dir/go/src/github.com/openfaas/faas/watchdog
git checkout tags/0.13.4
```
#### Create Dockerfile named Dockerfile.s390x with following contents:
```bash
FROM s390x/golang:1.10 as build

ARG VERSION
ARG GIT_COMMIT

RUN mkdir -p /go/src/github.com/openfaas/faas/watchdog
WORKDIR /go/src/github.com/openfaas/faas/watchdog

COPY vendor                     vendor
COPY metrics                    metrics
COPY types                      types
COPY main.go                    .
COPY handler.go                         .
COPY readconfig.go                  .
COPY readconfig_test.go             .
COPY requesthandler_test.go     .
COPY version.go                 .

# Run a gofmt and exclude all vendored code.
RUN test -z "$(gofmt -l $(find . -type f -name '*.go' -not -path "./vendor/*"))"

RUN go test -v ./...
# Stripping via -ldflags "-s -w"
RUN GOARCH=s390x CGO_ENABLED=0 GOOS=linux go build -a -ldflags "-s -w \
        -X main.GitCommit=$GIT_COMMIT \
        -X main.Version=$VERSION" \
        -installsuffix cgo -o watchdog . \
        && cp watchdog /fwatchdog

```

#### Build watchdog image
```bash
docker build -f Dockerfile.s390x -t openfaas/classic-watchdog:0.13.4 .
```
## Deploy a sample function
```bash
cd $work_dir/go/src/github.com/openfaas/faas-cli
./faas-cli new --lang python3 hello-python-faas
./faas-cli build -f hello-python-faas.yml
./faas-cli deploy -f ./hello-python-faas.yml
```

### Build ofc-bootstrap

```bash
go get -d github.com/openfaas-incubator/ofc-bootstrap
cd $GOPATH/src/github.com/openfaas-incubator/ofc-bootstrap/
git checkout 0.6.4
go build
```

### Build Openfaas Kafka Connector

```bash
go get github.com/openfaas-incubator/kafka-connector
cd $GOPATH/src/github.com/openfaas-incubator/kafka-connector
git checkout 0.3.3
docker build -f Dockerfile -t openfaas/kafka-connector:0.3.3-s390x .
```


### Build faas-netes

```bash
go get github.com/openfaas/faas-netes
cd $GOPATH/src/github.com/openfaas/faas-netes
git checkout 0.7.5
sed -i 's/RUN license-check/#RUN license-check/g' Dockerfile
sed -i 's/0.3.3/0.3.3-s390x/g' chart/kafka-connector/values.yaml
sed -i 's/0.7.3/0.7.5-s390x/g' chart/openfaas/values.yaml
sed -i 's/Always/IfNotPresent/g' chart/openfaas/values.yaml
sed -i 's/0.13.0/0.13.4-s390x/g' chart/openfaas/values.yaml
sed -i 's/0.7.1/0.7.2-s390x/g' chart/openfaas/values.yaml
sed -i 's/0.9.4/0.9.4-s390x/g' chart/openfaas/values.yaml
sed -i 's/v2.7.1/v2.7.1-s390x/g' chart/openfaas/values.yaml
sed -i 's/v0.16.1/v0.16.2-s390x/g' chart/openfaas/values.yaml
sed -i 's/0.11.2/0.11.2-s390x/g' chart/openfaas/values.yaml
sed -i 's/0.1.9/0.1.9-s390x/g' chart/openfaas/values.yaml
cd chart/ && helm package openfaas/ 
helm package kafka-connector/
mv openfaas-3.2.3.tgz ../docs && mv kafka-connector-0.2.2.tgz ../docs && cd ../
# make sure you reinitialize your local helm repo -
# helm repo index docs --url https://openfaas.github.io/faas-netes/ --merge ./docs/index.yaml
# start serving these charts using: helm serve&
docker build -f Dockerfile -t openfaas/faas-netes:0.7.5-s390x .
```

### Build openfaas-operator

```bash
go get github.com/openfaas-incubator/openfaas-operator
cd $GOPATH/src/github.com/openfaas-incubator/openfaas-operator
git checkout 0.9.4
docker build -f Dockerfile -t openfaas/openfaas-operator:0.9.4-s390x .
```

### Build faas-idler

```bash
go get github.com/openfaas-incubator/faas-idler
cd $GOPATH/src/github.com/openfaas-incubator/faas-idler
git checkout 0.1.9
docker build -f Dockerfile -t openfaas/faas-idler:0.1.9-s390x .
```

### Build Minio and Minio client image RELEASE.2019-05-14T23-57-45Z

Note: Docker build may hand while fetching/building Go modules.  You may want to kill the build process and start over again.

```bash
cd $work_dir
git clone https://github.com/minio/minio.git
cd minio
git checkout RELEASE.2019-05-14T23-57-45Z
docker build -t minio/minio:RELEASE.2019-05-14T23-57-45Z .

go get -d github.com/minio/mc
cd $GOPATH/src/github.com/minio/mc
git checkout RELEASE.2019-05-01T23-27-44Z
docker build -f Dockerfile -t minio/mc:RELEASE.2019-05-01T23-27-44Z .
```

### Build Sealed Secrets Controller image

```bash
mkdir $work_dir/sealed-secrets
cd $work_dir/sealed-secrets
```

Create Dockerfile with following contents:

```bash
FROM golang:1.12-alpine
RUN apk add --no-cache make git && go get github.com/bitnami-labs/sealed-secrets/cmd/kubeseal \
    &&  cd src/github.com/bitnami-labs/sealed-secrets/ \
    && make && chmod +x controller kubeseal \
    && cp controller /usr/local/bin/ && cp kubeseal /usr/local/bin/

EXPOSE 8080
ENTRYPOINT ["controller"]
```

Build Docker image for Sealed Secrets Controller

```bash
docker build -t quay.io/bitnami/sealed-secrets-controller:v0.7.0 .
```


### Build NGINX Ingress Controller 0.24.1

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/0.24.1/build_nginx-ingress-controller.sh
bash build_nginx-ingress-controller.sh -y
docker tag quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.24.1 quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.24.1
```

### Build kubeseal v0.7.0

```bash
go get -d github.com/bitnami-labs/sealed-secrets/cmd/kubeseal
cd $GOPATH/src/github.com/bitnami-labs/sealed-secrets/cmd/kubeseal
git checkout v0.7.0
go build
```

Note: Warnings related to No GO files should be ignored.

### Build Tiller 2.13.1

```bash
go get -d github.com/helm/helm
cd $GOPATH/src/github.com/helm/helm
git checkout v2.13.1
cd rootfs && wget https://storage.googleapis.com/kubernetes-helm/helm-v2.13.1-linux-s390x.tar.gz
tar -xzvf helm-v2.13.1-linux-s390x.tar.gz && cp linux-s390x/tiller . && cp linux-s390x/helm .
rm -rf helm-v2.13.1-linux-s390x.tar.gz linux-s390x/
docker build -f Dockerfile -t gcr.io/kubernetes-helm/tiller:v2.13.1 .
```

### Build openfaas-cloud:0.9.4

```bash
go get -d github.com/openfaas/openfaas-cloud
cd $GOPATH/src/github.com/openfaas/openfaas-cloud
git checkout 0.9.4
cd edge-router && docker build -f Dockerfile -t openfaas/edge-router:0.6.1 .
cd ../of-builder && docker build -f Dockerfile -t openfaas/of-builder:0.6.2 .
```

### Build k8s.gcr.io/defaultbackend-s390x:1.5

```bash
go get -d github.com/kubernetes/ingress-gce
cd $GOPATH/src/github.com/kubernetes/ingress-gce
git checkout v1.5.0
sed -i 's/ARG_BIN/404-server/g' Dockerfile.404-server
sed -i 's/ARG_ARCH/s390x/g' Dockerfile.404-server
sed -i 's/amd64/s390x/g' Makefile
make && cp .go/bin/404-server bin/s390x/
# leave the tag as amd64 otherwise we need to create local helm charts
docker build -f Dockerfile.404-server -t k8s.gcr.io/defaultbackend-amd64:1.5 .
```

### Build openfaas-fn images

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/git-tar
docker build -f Dockerfile -t functions/of-git-tar:0.13.0 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/buildshiprun
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/of-buildshiprun:0.11.1 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/github-event
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/github-event:0.8.0 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/import-secrets
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/import-secrets:0.3.3 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/system-metrics
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/system-metrics:0.1.1 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/github-status
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/github-status:0.3.6 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/garbage-collect
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/garbage-collect:0.4.4 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/pipeline-log
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/pipeline-log:0.3.3 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/github-push
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/github-push:0.7.3 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/audit-event
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/audit-event:0.1.2 .
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud/list-functions
cp ../git-tar/Dockerfile .
docker build -f Dockerfile -t functions/list-functions:0.4.8 .
docker tag functions/list-functions:0.4.8 functions/list-functions:0.4.7
```

```bash
cd $GOPATH/src/github.com/openfaas/openfaas-cloud
mkdir alpine && cd alpine && wget -q https://raw.githubusercontent.com/openfaas/faas/master/sample-functions/AlpineFunction/Dockerfile
sed -i 's/0.14.4/0.13.4/g' Dockerfile
docker build -f Dockerfile -t functions/alpine:latest .
cd ../ && rm -rf alpine/
```





























