## Setting up a development environment

### install node.js 

    apt-get install g++ make
    wget http://nodejs.org/dist/v0.6.15/node-v0.6.15.tar.gz
    tar -xvzf node-v0.6.15.tar.gz
    cd node-v0.6.15
    ./configure
    make
    sudo make install
    cd ..
    rm node-v0.6.15.tar.gz
    rm -rf node-v0.6.15


### Get code and isntall dependencies

    git clone git@github.com:mycozycloud/cozy-home.git
    cd cozy-home
    npm install

### Work on backend

    supervisor -x coffee -e coffee server.coffee

### Work on frontend

    cd client
    brunch watch