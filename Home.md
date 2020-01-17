### TSServer is using 100% CPU 
* Title:	TSServer is using 100% CPU on VS Code 1.33 · Issue #71886 · microsoft/vscode
  * Url:	https://github.com/microsoft/vscode/issues/71886

Try deleting ATA cache folder (below) and see if that fixes the problem.
```
C:\Users\(your username)\AppData\Local\Microsoft\TypeScript\
/home/(your username)/.cache/typescript/
```


### Sample RxJS TypeScript Project with F5 Debugging
* Title:	Ggg.Angular/apps/apps-docs/www.learnrxjs.io/operators/combination/forkjoin.html/intro2-OBSERVABLES-COMPLETING-AFTER-DIFFERENT-DURATIONS at master · reyou/Ggg.Angular
  * Url:	https://github.com/reyou/Ggg.Angular/tree/master/apps/apps-docs/www.learnrxjs.io/operators/combination/forkjoin.html/intro2-OBSERVABLES-COMPLETING-AFTER-DIFFERENT-DURATIONS


### Specifying Multiple Types or Any Type

```
export class TempConverter {
    static convertFtoC(temp: number): string {
        return ((parseFloat(temp.toPrecision(2)) - 32) / 1.8).toFixed(1);
    }
    static convertFtoC2(temp: number | string): string {
        let value: number = (<number>temp).toPrecision ? <number>temp : parseFloat(<string>temp);
        return ((parseFloat(value.toPrecision(2)) - 32) / 1.8).toFixed(1);
    }
    static convertFtoC3(temp: number | string): string {
        let value: number = (temp as number).toPrecision ? temp as number : parseFloat(<string>temp);
        return ((parseFloat(value.toPrecision(2)) - 32) / 1.8).toFixed(1);
    }
    static convertFtoC4(temp: any): string {
        let value: number;
        if ((temp as number).toPrecision) {
            value = temp;
        } else if ((temp as string).indexOf) {
            value = parseFloat(<string>temp);
        } else {
            value = 0;
        }
        return ((parseFloat(value.toPrecision(2)) - 32) / 1.8).toFixed(1);
    }

}
```

***
### Update
```
$ npm i -g npm
$ npm install -g typescript@latest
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