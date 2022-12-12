Add the following vs code configuration
`{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Odoo",
            "type": "python",
            "request": "launch",
            "stopOnEntry": false,
            "python": "C:\\Users\\pdessaignes\\AppData\\Local\\Programs\\Python\\Python310\\python.exe",
            "console": "integratedTerminal",
            "program": "${workspaceRoot}\\odoo-bin",
            "args": [
                "--config=${workspaceRoot}\\odoo.conf"
                , "-i base"//install the odoo database and the base module
            ],
            "cwd": "${workspaceRoot}",
            "env": {},
            "envFile": "${workspaceRoot}/.env",
            "debugOptions": [
                "RedirectOutput"
            ]
        }
    ]
}`