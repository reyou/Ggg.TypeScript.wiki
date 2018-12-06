***
### Update
```
$ npm i -g npm
$npm install -g typescript@latest
```
***
### VS Code Shortcuts
```
CTRL + P -> Search Files
```
***
### Smart code stepping
This makes async/await debugging easier.

https://code.visualstudio.com/updates/vApril#_smart-code-stepping

### launch.json
```
{
  "type": "node",
  "request": "launch",
  "name": "Mocha Current File",
  "program": "${workspaceFolder}/node_modules/mocha/bin/_mocha",
  "args": [
    "-u",
    "tdd",
    "--timeout",
    "999999",
    "--colors",
    "${file}"
  ],
  "smartStep": true,
  "skipFiles": [
    "<node_internals>/**"
  ],
  "internalConsoleOptions": "openOnSessionStart"
}
```
***