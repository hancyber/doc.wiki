## Docker ( *about CD, Orchestration...* ) 
###### based on *ubuntu 16.04*
-------------------------------------------------------

1. **docker install**

    ```console
    $ curl -fsSL https://get.docker.com/ | sudo sh
    $ sudo usermod -aG docker $USER
    ```

2. **docker swarm**

    \- manager
    ```console
    $ docker swarm init --advertise-addr <MANAGER-IP>
    ```

    \- worker
    ```console
    $ docker swarm join --token <join-token>
    ```

    \- promote
    ```console
    $ docker node promote <reachable nodes>
    ```

3. **docker registry**

    \- /etc/init.d/docker
    ```vim   
    DOCKER_OPTS=--insecure-registry <private-registry-ip>:5000
    ```

    \- /etc/docker/daemon.json
    ```vim
    { "insecure-registries":["<private-registry-ip>:5000"] }
    ```

    \- docker run registry
    ```console
    $ docker run -d -p 5000:5000 --restart=always --name registry --mount type=bind,src=<host-registry-repository>,dst=/var/lib/registry registry:2
    ```

4. **docker compose install**

    ```console
    $ sudo curl -L https://github.com/docker/compose/releases/download/<releases-version>/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
    $ sudo chmod +x /usr/local/bin/docker-compose
    ```

5. **docker deploy**
    
    \- docker stack deploy
    ```console
    $ docker stack deploy -c <docker-compose-file> <stack-name>
    ```
    > ###### _docker-compose.yml_
    ```yml
    version: '3.2'
    services:
      td-agent:
        image: 10.120.2.73:5000/hancyber-tdagent:1.0.0
        environment:
          TZ: Asia/Seoul
        ports:
          - "5201:5201" 
        volumes:
          - type: bind
            source: /data/hancyberGrp01/fluentd/conf
            target: /etc/td-agent
          - type: bind
            source: /localdata/log
            target: /var/log/td-agent
          - type: bind
            source: /localdata/test
            target: /data
          - type: bind
            source: /etc/localtime
            target: /etc/localtime
        deploy:
          replicas: 3
          resources:
            limits:
              cpus: '1'
              memory: 4G
          restart_policy:
            condition: on-failure

      visualizer:
        image: dockersamples/visualizer:stable
        ports:
          - "8080:8080" 
        volumes:
          - "/var/run/docker.sock:/var/run/docker.sock" 
        deploy:
          placement:
            constraints: [node.role == manager]
    ```

6. ***etc***

    \- docker service
    ```console
    $ docker service create -t --name td-agent --replicas 3 -e TZ=Asia/Seoul \
    > --mount type=bind,src=/data/hancyberGrp01/fluentd/conf,dst=/etc/td-agent \ 
    > --mount type=bind,src=/localdata/log,dst=/var/log/td-agent \
    > --mount type=bind,src=/etc/localtime,dst=/etc/localtime \
    > --mount type=bind,src=/localdata/test,dst=/data \
    > -p 5201:5201 -p 9292:9292 10.120.2.73:5000/hancyber-tdagent:1.0.0
    ```

    \- docker image backup/restore
    ```console
    $ docker save <image name> > <backup-image name>
    $ docker load < <backup-image name>
    ```