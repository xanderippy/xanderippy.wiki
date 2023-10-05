# pushit
## basic flow
    * compatible device/os/agent with automatic permission prompt
        1. user visits a pushit-enabled job-site
        2. browser displays the permission prompt i.e.
            ![edge-perm.png](https://pushme.jobszine.com/screens/edge-perm.png)
        3. 
## job site setup
* add extrnal script tag for tracker script
    * `<script src="https://pushit.senditlabs.com/push-tracker/{domain_id}"></script>`
* host service worker script named `pushit-sw.js` at root directory with the ff. content:
    * `importScripts("https://pushit.senditlabs.com/service-worker/{domain_id}");`

## browser tests
* compatible
    * os: windows, android, macos, linux
    * device: desktop/tablet
        * agents: automatic permission prompt
            * chrome
            * edge
            * opera
        * agents: manual permission prompt
            * brave
            * firefox
            * safari
    * device: mobile/tablet
        * agents: automatic permission prompt
            * chrome
            * chrome mobile
            * edge mobile
            * opera mobile
        * agents: manual permission prompt
            * firefox
                * BUG: fails to open url on click
* incompatible
    * for these, tracker script will only load minimal code
    * os: ios
    * agents: bot

