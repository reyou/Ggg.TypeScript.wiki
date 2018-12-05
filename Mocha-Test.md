***
### npm i
```
$ npm install --save-dev typescript
$ npm install chai mocha ts-node @types/chai @types/mocha --save-dev
```
***
### launch.json
```
{
      "type": "node",
      "request": "launch",
      "name": "Mocha Test (TypeScript)",
      "cwd": "${workspaceRoot}",
      "program": "${workspaceFolder}/node_modules/mocha/bin/_mocha",
      "args": [
        "-u",
        "tdd",
        "-r",
        "ts-node/register",
        "--timeout",
        "999999",
        "--colors",
        "${file}"
      ],
      "internalConsoleOptions": "openOnSessionStart"
    }
```
***
### hello-world.ts
```
export const hello = () => "Hello world!";
```
***
### hello-world.spec.ts
```
import { hello } from "./hello-world";
import { expect } from "chai";
import "mocha";

describe("Hello function", () => {
  it("should return hello world", () => {
    const result = hello();
    expect(result).to.equal("Hello world!");
  });
});
```
***