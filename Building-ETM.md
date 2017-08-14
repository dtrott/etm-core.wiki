# Clone Repositories

In order to build ETM you will need these four projects:

    git clone https://github.com/dtrott/zookeeper-common.git
    git clone https://github.com/dtrott/etm-identity.git
    git clone https://github.com/dtrott/etm-api.git
    git clone https://github.com/dtrott/etm-core.git

# Build Projects

Each of the projects listed above need to be built in order:   Zookeeper, identity, api and then core.

    cd zookeeper-common
    mvn clean install

    cd ../etm-identity
    mvn clean install

    cd ../etm-api
    mvn clean install

    cd ../etm-core
    mvn clean install


# Test ETM

    cd ../etm-core/
    mvn clean install
