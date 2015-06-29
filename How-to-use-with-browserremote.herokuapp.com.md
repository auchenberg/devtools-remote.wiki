# How to use with browserremote.herokuapp.com

1. User needs to download BrowserRemote to their computer from https://github.com/auchenberg/browser-remote/archive/master.zip
2. Open Chrome -> Extensions -> Load unpacked extension -> Choose ``chrome-extension`` folder from the unzipped folder of master.zip
3. You or the user needs to call the API ``window.remoteDebug.getDebugSocket('Demo')`` from the page you want to debug
4. Visit ``http://browserremote.herokuapp.com/json`` and copy the `devtoolsFrontendUrl` for the relevant target
5. Open new tab in Chrome with the copied URL
6. Enjoy the show

**NOTICE** There's absolutely no privacy here. Everyone can access the connections if they know the URL.