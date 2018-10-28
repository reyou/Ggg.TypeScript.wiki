***
### Update
```
npm i -g npm
```
```
npm install -g typescript@latest
```
***
### Shortcuts
```
CTRL + P -> Search Files
```
***
### Smart code stepping
This will make async/await debugging easier.

https://code.visualstudio.com/updates/vApril#_smart-code-stepping

### launch.json
```
 {
      "type": "node",
      "request": "launch",
      "name": "Launch current file w/ ts-node",
      "protocol": "inspector",
      "args": ["${relativeFile}"],
      "cwd": "${workspaceRoot}",
      "smartStep": true,
      "runtimeArgs": ["-r", "ts-node/register"],
      "internalConsoleOptions": "openOnSessionStart"
    }
```
***