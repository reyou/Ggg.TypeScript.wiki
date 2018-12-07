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
* https://code.visualstudio.com/docs/editor/debugging
* https://code.visualstudio.com/updates/vApril#_smart-code-stepping

This makes async/await debugging easier.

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