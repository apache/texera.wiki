Current: 
```
.
├── CONTRIBUTING.md
├── DISCLAIMER
├── Dockerfile
├── LICENSE
├── NOTICE
├── README.md
├── core
│   ├── access-control-service
│   │   ├── build.sbt
│   │   ├── project
│   │   └── src
│   ├── amber
│   │   ├── DESCRIPTION
│   │   ├── README.md
│   │   ├── amber.iml
│   │   ├── build.sbt
│   │   ├── operator-requirements.txt
│   │   ├── project
│   │   ├── r-requirements.txt
│   │   ├── requirements.txt
│   │   ├── src
│   │   └── user-resources
│   ├── auth
│   │   ├── build.sbt
│   │   └── src
│   ├── build.sbt
│   ├── computing-unit-managing-service
│   │   ├── build.sbt
│   │   ├── project
│   │   └── src
│   ├── config
│   │   ├── build.sbt
│   │   └── src
│   ├── config-service
│   │   ├── build.sbt
│   │   └── src
│   ├── dao
│   │   ├── build.sbt
│   │   └── src
│   ├── file-service
│   │   ├── build.sbt
│   │   └── src
│   ├── gui
│   │   ├── README.md
│   │   ├── angular.json
│   │   ├── coverage
│   │   ├── custom-webpack.config.js
│   │   ├── git-version.js
│   │   ├── gui.iml
│   │   ├── karma.conf.js
│   │   ├── migrations.json
│   │   ├── nx.json
│   │   ├── package.json
│   │   ├── proxy.config.json
│   │   ├── src
│   │   ├── tsconfig.json
│   │   └── yarn.lock
│   ├── project
│   │   ├── build.properties
│   │   ├── plugins.sbt
│   │   └── project
│   ├── pyright-language-server
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── pyright-language-server.iml
│   │   ├── src
│   │   ├── tsconfig.json
│   │   └── yarn.lock
│   ├── scripts
│   │   ├── add-computing-unit-worker.sh
│   │   ├── build-services.sh
│   │   ├── build.sh
│   │   ├── computing-unit-managing-service.sh
│   │   ├── config-service.sh
│   │   ├── config.php
│   │   ├── cron-restart-crashed-worker.sh
│   │   ├── deploy-daemon.sh
│   │   ├── deploy-docker.sh
│   │   ├── file-service.sh
│   │   ├── fix-format-all.sh
│   │   ├── forum
│   │   ├── gui-dev.sh
│   │   ├── gui-proto-gen.sh
│   │   ├── gui.sh
│   │   ├── install-nltk.sh
│   │   ├── python-language-server.sh
│   │   ├── python-proto-gen.sh
│   │   ├── server.sh
│   │   ├── shared-editing-server.sh
│   │   ├── sql
│   │   ├── terminate-daemon.sh
│   │   ├── workflow-compiling-service.sh
│   │   └── workflow-computing-unit.sh
│   ├── util
│   │   └── project
│   ├── workflow-compiling-service
│   │   ├── build.sbt
│   │   ├── project
│   │   └── src
│   ├── workflow-core
│   │   ├── build.sbt
│   │   └── src
│   └── workflow-operator
│       ├── build.sbt
│       ├── project
│       └── src
└── deployment
    ├── README.md
    ├── build-all.sh
    ├── computing-unit-master.dockerfile
    ├── computing-unit-worker.dockerfile
    ├── config-service.dockerfile
    ├── file-service.dockerfile
    ├── k8s
    │   ├── README.md
    │   └── texera-helmchart
    ├── merge-image-tags.sh
    ├── postgres17-pgroonga.dockerfile
    ├── pylsp
    │   ├── Dockerfile
    │   ├── python-language-server.yaml
    │   └── run_pylsp.sh
    ├── single-node
    │   ├── README.md
    │   ├── docker-compose.yml
    │   └── nginx.conf
    ├── texera-web-application.dockerfile
    ├── workflow-compiling-service.dockerfile
    ├── workflow-computing-unit-managing-service.dockerfile
    └── y-websocket-server
        ├── Dockerfile
        └── package.json

```


New proposal:

```
.
├── CONTRIBUTING.md
├── DISCLAIMER
├── Dockerfile
├── LICENSE
├── NOTICE
├── README.md
├── amber
│   ├── DESCRIPTION
│   ├── README.md
│   ├── amber.iml
│   ├── build.sbt
│   ├── operator-requirements.txt
│   ├── project
│   ├── r-requirements.txt
│   ├── requirements.txt
│   ├── src
│   └── user-resources
├── auth
│   ├── build.sbt
│   └── src
├── config
│   ├── build.sbt
│   └── src
├── dao
│   ├── build.sbt
│   └── src
├── gui
│   ├── README.md
│   ├── angular.json
│   ├── coverage
│   ├── custom-webpack.config.js
│   ├── git-version.js
│   ├── gui.iml
│   ├── karma.conf.js
│   ├── migrations.json
│   ├── nx.json
│   ├── package.json
│   ├── proxy.config.json
│   ├── src
│   ├── tsconfig.json
│   └── yarn.lock
├── project
│   ├── build.properties
│   ├── plugins.sbt
│   └── project
├── sql
│   ├── build.sbt
│   └── src
├── util
│   └── project
├── workflow-core
│   ├── build.sbt
│   └── src
├── workflow-operator
│   ├── build.sbt
│   ├── project
│   └── src
├── services
│   ├── access-control-service
│   │   ├── build.sbt
│   │   ├── project
│   │   └── src
│   ├── computing-unit-managing-service
│   │   ├── build.sbt
│   │   ├── project
│   │   └── src
│   ├── config-service
│   │   ├── build.sbt
│   │   └── src
│   ├── file-service
│   │   ├── build.sbt
│   │   └── src
│   ├── pyright-language-server
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── pyright-language-server.iml
│   │   ├── src
│   │   ├── tsconfig.json
│   │   └── yarn.lock
│   └── workflow-compiling-service
│       ├── build.sbt
│       ├── project
│       └── src
└── bin                      # (renamed from scripts; includes deployment)
    ├── add-computing-unit-worker.sh
    ├── build-services.sh
    ├── build.sh
    ├── computing-unit-managing-service.sh
    ├── config-service.sh
    ├── config.php
    ├── cron-restart-crashed-worker.sh
    ├── deploy-daemon.sh
    ├── deploy-docker.sh
    ├── file-service.sh
    ├── fix-format-all.sh
    ├── forum
    ├── gui-dev.sh
    ├── gui-proto-gen.sh
    ├── gui.sh
    ├── install-nltk.sh
    ├── python-language-server.sh
    ├── python-proto-gen.sh
    ├── server.sh
    ├── shared-editing-server.sh
    ├── terminate-daemon.sh
    ├── workflow-compiling-service.sh
    ├── workflow-computing-unit.sh
    └── deployment
        ├── README.md
        ├── build-all.sh
        ├── computing-unit-master.dockerfile
        ├── computing-unit-worker.dockerfile
        ├── config-service.dockerfile
        ├── file-service.dockerfile
        ├── k8s
        │   ├── README.md
        │   └── texera-helmchart
        ├── merge-image-tags.sh
        ├── postgres17-pgroonga.dockerfile
        ├── pylsp
        │   ├── Dockerfile
        │   ├── python-language-server.yaml
        │   └── run_pylsp.sh
        ├── single-node
        │   ├── README.md
        │   ├── docker-compose.yml
        │   └── nginx.conf
        ├── texera-web-application.dockerfile
        ├── workflow-compiling-service.dockerfile
        ├── workflow-computing-unit-managing-service.dockerfile
        └── y-websocket-server
            ├── Dockerfile
            └── package.json
```