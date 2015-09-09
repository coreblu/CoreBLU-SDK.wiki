Welcome to the CoreBLU-SDK wiki!

Coreblu sdk provides beacon scanning functionality for any ordinary/iBeacon. 

Complete SDK documentation can be found here: http://www.coreblu.com/documentation/sdk/config-app/


Add the following permission to AndroidManifest.xml

      <uses-permission android:name="android.permission.BLUETOOTH" />
      <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />

Add CoreBLU services to AndroidManifest.xml

       <service
             android:name="coreblu.SDK.Service.CorebluBeaconService"
             android:exported="true" />
       <service
             android:name="coreblu.SDK.Service.corebluScanService"
             android:exported="true" />

Scanning:

		CorebluDeviceManager mCorebluDeviceManager =
                                 CorebluDeviceManager.getInstance(getApplicationContext());
Start scanning all beacons:

     mCorebluDeviceManager.startAllBeaconScan(new AnyBeaconListener() {

			@Override
			public void onException(Exception arg0) {
				// TODO Auto-generated method stub
				arg0.printStackTrace();

			}

			@Override
			public void onAnyBeaconFound(AnyBeacon arg0) {
				// TODO Auto-generated method stub
				Log.i("Beacon Found",arg0.getMacAddress());
				
				

			}
		});
	
Start scanning ibeacons:

      mCorebluDeviceManager.startiBeaconScan(new iBeaconListener() {

			@Override
			public void oniBeaconFound(iBeacon arg0) {
				// TODO Auto-generated method stub
				Log.i("IBeacon Found",arg0.getMacAddress());
				
				
			}

			@Override
			public void onException(Exception arg0) {
				// TODO Auto-generated method stub

			}
		});


Scan iBeacons in Region:
  
    mCorebluDeviceManager.startiBeaconScan(new IBeaconsInRegionListner() {
			@Override
			public void IBeaconsInRegion(Collection<iBeacon> beacons , Region region) {
				// TODO Auto-generated method stub
				Log.i("Beacons Found" ,"Beacon Count:"+beacons.size()+" Region:"+region.getName());
			}

			@Override
			public void didExitRegion(Region region) {
				// TODO Auto-generated method stub
			}

			@Override
			public void didEnterRegion(Region region) {
				// TODO Auto-generated method stub
			}
		} , new Region("bee", "8c5e1368-1269-11e5-9493-1697f925ec7b",null, null));

Stop scan:

      mCorebluDeviceManager.stopScan();

Configuration:

      CorebluiBeaconConfiguration mCorebluiBeaconConfiguration= 
      CorebluiBeaconConfiguration.getInstance(getApplicationContext(),iBeacon#getDevice,mCallBack);
      boolean connected = false ;
      CorebluiBeaconConfiguration.CallBack mCallBack;
      
      mCorebluiBeaconConfiguration.connect();
      
      mCallBack = new CorebluiBeaconConfiguration.CallBack(){

      		@Override
      		public void onStateChanged(int paramInt) {
      			// TODO Auto-generated method stub
      			if(state == CorebluiBeaconConfiguration.STATE_CONNECTED)
          		{
          			showToast("Connected");
          			connected=true;
          
          		}
      			
      			
      		}

      		@Override
      		public void onUuidReady(String paramString) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
      		public void onConnectTimeoutReady(int paramInt) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
      		public void onTxPowerReady(int paramInt) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
      		public void onMajorMinorReady(int paramInt1, int paramInt2) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
      		public void onIntervalReady(float paramFloat) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
	        public void onTagInfoReady(TagInfo info) {
		       // TODO Auto-generated method stub
	        
              }

      		@Override
      		public void onRssiReady(int paramInt) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
      		public void onCharacteristicsWrite(
      				CharacteristicsResponce paramCharacteristicsResponce) {
      			// TODO Auto-generated method stub
      			
      		}

      		@Override
      		public void onError(int paramInt) {
      			// TODO Auto-generated method stub
      			
      		}
      		};
      		
      
When connected configuration can be written as

      	if(!connected)
      		{
      			showToast("Not Connected");
      			return;
      		}
      		showToast("writing...");
      
      		int major = 2;
      		int minor = 2;
      		UUID mUUID = UUID.fromString("8c5e1368-1269-11e5-9493-1697f925ec7b");
      		float interval = Float.parseFloat("0.1");
      		int rssi = -2;
      		int conneatTimeout = 255;
      		int txpower = 1;//for 4dbm see java doc
      		CorebluiBeaconCharacteristic mCorebluiBeaconCharacteristic = new CorebluiBeaconCharacteristic(major, minor, rssi,mUUID, txpower, interval, conneatTimeout);
      		mCorebluiBeaconConfiguration.setiBeaconCharacteristic(mCorebluiBeaconCharacteristic);
      
      
      	
            
            


Turn on LED

		if(connected)
				{
					mCorebluiBeaconConfiguration.TurnOnLED();
				}
				
Turn on Buzzer

		if(connected)
				{
					mCorebluiBeaconConfiguration.TurnOnBuzzer();
				}