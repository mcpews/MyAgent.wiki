> If you want to install myagent,you should install Node.JS first.
> For a tutorial of installing nodejs in linux,check [this page](https://github.com/mcpews/MyAgent/wiki/installing-nodejs).
# Global install
> Global install is the easiest way to install myagent.
```
npm i myagent -g
```
Then wait for installation complete.  
When install is done,easily execute command `myagent` to execute myagent.
# Clone install
```
git clone https://github.com/mcpews/MyAgent.git
# If you're using ssh,do it: git clone git@github.com/mcpews/MyAgent.git
cd MyAgent
npm i
```
In this way,to execute myagent,do `node /path/to/myagent/myagent.js`.