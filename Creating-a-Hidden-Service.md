
```java
TorNetLayerUtil torNetLayerUtil = null;

    try {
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