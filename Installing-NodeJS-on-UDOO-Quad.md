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

# as root
PORT=8000 WEBSOCKET=http://localhost:8001 npm start
```

Login on udooquad as user `ubuntu`

TODO

<!-- EOF -->