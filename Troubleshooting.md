# Troubleshooting

### OLED is showing master down

SSH into robot after connecting to hotspot, open command prompt below command. 

“ ssh [adi-robotics-kit@192.168.125.1](mailto:adi-robotics-kit@192.168.125.1) “

And enter password “einfochips”. Once you ssh into the system enter below command to restart the services.

```
“ sudo systemctl restart multinode.service ”
“sudo systemctl restart foxglovewebsocket.service ”
```

Once you restart verify if it is working or not by seeing the status or by log

```
“ sudo systemctl status multinode.service ”
“ sudo systemctl status foxglovewebsocket.service ”
OR
“ sudo journalctl -fu multimode ” 
“sudo journalctl -fu foxglovewebsocket ”
```