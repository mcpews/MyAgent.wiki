Server command is the command in MyAgent to control your myagent server,but not in client.
## Commands List
- `-listid`
- `-kickid <Client ID>`
- `-exit` Alias:`-bye`,`-quit`
- `-reset` Alias:`-reboot`,`-reload`,`-restart`
- `-repl`
- Commands without `-` will execute in all clients.
## Commands
### listid
List all ids.
### kickid
Kick a client that id you specified.
### exit
Terminate all ws clients,and then exit myagent.
### reset
Terminate all ws clients,empty the ws pool,then reset ID pool.
### repl
Enter repl console.