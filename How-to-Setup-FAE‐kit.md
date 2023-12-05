## To Bringup the robot and foxglove
### To add hotspot service file
```
sudo cp hotspot.service /lib/systemd/system/.
sudo cp hotspot.sh /usr/bin/.
sudo systemctl enable hotspot.service
sudo systemctl start hotspot.service
```
### To add multinode service file
```
sudo cp multinode.service /lib/systemd/system/.
sudo systemctl enable multinode.service
sudo systemctl start multinode.service
```
### To add foxglove service file
```
sudo cp foxglovewebsocket.service /lib/systemd/system/.
sudo systemctl enable foxglovewebsocket.service
sudo systemctl start foxglovewebsocket.service
```

