# Snake-Ping

## Work in Progress

Tested on Ubuntu 20.04 with crapd

**Dependencies**<br />
Python 3.7 or higher<br />
```
pip3 install bs4 pyppeteer
apt-get -y install chromium-browser
cp config.example.json config.json
```

Debian 11 (bullseye) replaced `chromium-browser` with just `chromium`,
so on that release and newer use `apt-get -y install chromium`.</br>

**Known Bugs**<br />
- May crash sometimes (fill a tiket, if it does)
- Country Mapping may break depending on Plugin and Country

**Chromium**<br />
You may have to edit "executablePath" in the config.json</br>
If you are using snap, the default should be fine.</br>

**Examples**<br />

Keep `snake.py` where it is and run it from inside the repository directory:
the `Plugins` import is resolved relative to `snake.py` itself, while
`config.json` and the `Plugins` listing are read relative to the current
directory. A copied or moved `snake.py` run from elsewhere fails with
`ModuleNotFoundError: No module named 'Plugins'`.</br>

To Ping from all Nodes located in the Netherlands
```
python3 snake.py NL 1.1.1.1
```

To Ping from all Nodes, worldwide</br>
Disabled for some plugins, due the amount of requests that would result in
```
python3 snake.py any 1.1.1.1
```

To find the lowest route in-between 2 Servers in 2 different countries
```
python3 snake.py UK,NL compare
```