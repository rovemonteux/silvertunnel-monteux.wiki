_Tor_ makes it possible for users to hide their locations while offering various kinds of services, such as web publishing or an instant messaging server. Using _Tor_ "rendezvous points," other _Tor_ users can connect to these hidden services, each without knowing the other's network identity.

A _hidden service_ needs to advertise its existence in the _Tor_ network before clients will be able to contact it.

More information on _Hidden Services_: [https://www.torproject.org/docs/hidden-services.html.en](https://www.torproject.org/docs/hidden-services.html.en)

The following snippet connects to the _Tor_ network, starts a _Hidden Service server socket_, advertise its address, and waits for a client connection. On connection, it displays the request and disconnects the client.

```java
NetLayer torLayer = null;
TorNetLayerUtil torNetLayerUtil = null;

    try {
                torLayer = NetFactory.getInstance().getNetLayerById(NetLayerIDs.TOR_OVER_TLS_OVER_TCPIP);
		torNetLayerUtil = TorNetLayerUtil.getInstance();
		File directory = new File("service"); 
		if (!(directory.exists())) {
			directory.mkdir();
			TorHiddenServicePrivateNetAddress newNetAddress = torNetLayerUtil.createNewTorHiddenServicePrivateNetAddress();
			torNetLayerUtil.writeTorHiddenServicePrivateNetAddressToFiles(directory, newNetAddress); 
			newNetAddress = null;
		}
		TorHiddenServicePrivateNetAddress netAddress = torNetLayerUtil.readTorHiddenServicePrivateNetAddressFromFiles(directory, true);
	    TorHiddenServicePortPrivateNetAddress netAddressWithPort = new TorHiddenServicePortPrivateNetAddress(netAddress, 80);
	    LOG.info("Creating server socket in port 80 on Tor layer");
	    TorNetServerSocket netServerSocket = (TorNetServerSocket)torLayer.getLayer().createNetServerSocket(null, netAddressWithPort);
	    LOG.info("Created server socket for hidden service "+netServerSocket.getHostname()+" - listening for incoming connections");
	    while (true) {
	        final NetSocket netSocket = netServerSocket.accept();
	        new Thread() {
	            @Override
	            public void run() {
	                try {
	                    BufferedInputStream in = new BufferedInputStream(netSocket.getInputStream());
	                    String message = IOUtils.toString(in, "UTF-8");
	                    LOG.warn("Incoming message: "+message);
	                } catch (Exception e) {
	                    
	                } finally {
	                    try {
							netSocket.close();
						} catch (IOException e) {
							e.printStackTrace();
						}
	                }
	            }
	        }.start();
	    }
	}
	catch (Exception e) {
		e.printStackTrace();
	}
```