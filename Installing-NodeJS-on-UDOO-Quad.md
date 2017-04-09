TODO

See <https://github.com/nodesource/distributions>

```
# as root
# ssh udooer@192.168.40.15
curl -sL https://deb.nodesource.com/setup_7.x | bash -
apt-get install -y nodejs

# as user
git clone https://github.com/kuruho/frontend
cd frontend
npm install

node ws_test_server.js&
PORT=7000 WEBSOCKET_URL=http://0.0.0.0:7001 npm start&
```

Login on udooquad as user `ubuntu`

TODO

<!-- EOF -->