Welcome to the cloud-dleyna wiki!

## Documentation

This is the documentation for the current implementation. See the [draft preview](wiki/Draft-preview) section for the upcoming API.

### [Media Content API Specification](http://01org.github.com/cloud-dleyna/mediacontent.html)
### [Media Server API Specification](http://01org.github.com/cloud-dleyna/mediaserver.html)
### [Media Renderer API Specification](http://01org.github.com/cloud-dleyna/mediarenderer.html)

### [dLeyna](https://01.org/dleyna/)
dLeyna is an umbrella project, hosting a number of DLNA middleware components. Cloud-dleyna is implemented on top of the [dleyna-server DBus API](https://github.com/01org/dleyna-server/blob/master/doc/server/dbus/API.txt) and the  [dleyna-renderer DBus API](https://github.com/01org/dleyna-renderer/blob/master/doc/server/dbus/API.txt)
 

## Live demo
Commands for running the [cloudeebus](https://github.com/01org/cloudeebus) server from the cloud-dleyna main folder, traces enabled:
### [cloud-dleyna](http://01org.github.com/cloud-dleyna/index.html?host=127.0.0.1&port=9000) DMP / DMC application.
	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST

### [cloud-dleyna](http://01org.github.com/cloud-dleyna/dmc/index.html?host=127.0.0.1&port=9000) mobile DMC application.
	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST
