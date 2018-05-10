The configuration file is located at `/usr/local/updateUtil/config.json`

`downloadURL` http(s) link to where you have the macOS pkg 

`version` Version of macOS that the pkg has

When building the application you will modify the `pkg/config.json` and it will copy it in to the built pkg after running `npm run pkg`.

