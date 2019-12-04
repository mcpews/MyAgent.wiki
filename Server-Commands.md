Server commands is the commands in MyAgent to control your myagent server,instead of connected clients.
## Command List
- `-listid`
- `-kickid <Client ID>`
- `-exit` Alias:`-bye`,`-quit`
- `-reset` Alias:`-reboot`,`-reload`,`-restart`
- `-repl`
- Commands without `-` will be executed in all clients.
## Commands
### listid
List all ids.
### kickid
Kick a client that id you specified.(Terminate connection)
### exit
Terminate all ws clients,and then exit myagent.
### reset
Terminate all ws clients,empty the ws pool,then reset ID pool.
### repl
Enter repl console.