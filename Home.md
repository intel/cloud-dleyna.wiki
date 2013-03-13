Welcome to the cloud-dleyna wiki!

## Documentation
### [Media Content API Specification](http://01org.github.com/cloud-dleyna/mediacontent.html)
### [Media Server API Specification](http://01org.github.com/cloud-dleyna/mediaserver.html)
### [Media Renderer API Specification](http://01org.github.com/cloud-dleyna/mediarenderer.html)

### [dLeyna](https://01.org/dleyna/)
dLeyna is an umbrella project, hosting a number of DLNA middleware components. Cloud-dleyna is implemented on top of the dLeyna [media-service-upnp DBus API](https://github.com/01org/media-service-upnp/blob/master/doc/API.txt) and the  dLeyna [renderer-service-upnp DBus API](https://github.com/01org/renderer-service-upnp/blob/master/doc/API.txt)
 

## Live demo
Commands for running the cloudeebus server from the cloud-dleyna main folder, traces enabled:
### [cloud-dleyna](http://01org.github.com/cloud-dleyna) DMP / DMC application.
	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST

### [cloud-dleyna](http://01org.github.com/cloud-dleyna/dmc/index.html?host=127.0.0.1&port=9000) mobile DMC application.
	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST
