# How can I install the project ?

- git clone https://github.com/CPNV-ES/notice.git
- npm i
- npm run start


# How can I debug my code ?

You can use the following debug configuration for vscode.

Put this in your launch.json config file :

```json
{
    "configurations": [
        {
           "name": "Launch Chrome",
            "type": "chrome",
            "request": "launch",
            "url": "http://localhost:3000",
            "webRoot": "${workspaceFolder}"
        }
    ]
}
``