## KEENIO_HTTP : HTTP sockets handler

## KEENIO_CLIENT : KeenIO http_client

## KEENIO_HTTP::reqURL : Request url

## Setting Keys;

	KEENIO_CLIENT kCLIENT; //KEENIO CLIENT
	
	kCLIENT.masterKey("<master_key>");
	
	kCLIENT.readKey("<read_key>");
	
	kCLIENT.writeKey("<write_key>");


## Adding headers
	KEENIO_HTTP kHTTP; //KEENIO_HTTP_CLIENT
	
	kHTTP.addHeader("User-Agent", "Carrots/KeenIO HTTP-1.0");

	kHTTP.addDefHeaders(); // Adds default HTTP headers required for a response.


## Adding query params
	
	Parameters are appended to the final string

	KEENIO_HTTP kHTTP; //KEENIO_HTTP_CLIENT
	
	kHTTP.addParam("api_key", "mykey");

	//QUERY URL:: https://api.keen.io/3.0/projects/<project_id>/queries/count?api_key=mykey


========================================================================
    Complete example
========================================================================

	int main() {
		KEENIO_CLIENT* kCLIENT = new KEENIO_CLIENT();
		kCLIENT->kHTTP.reqURL = "https://api.keen.io/3.0/projects/<project_id>/events";
		kCLIENT->kHTTP.addDefHeaders();

		kCLIENT->kHTTP.addParam("api_key", kCLIENT->kHTTP._masterKey);
		kCLIENT->kHTTP.addParam("event_collection", "pageview");
		kCLIENT->kHTTP.addParam("timezone", "UTC");
		kCLIENT->kHTTP.addParam("timeframe", "this_14_days");

		kCLIENT->request(kCLIENT->kHTTP);

		printf(kCLIENT->body.c_str());
		
		//QUERY URL:: https://api.keen.io/3.0/projects/<project_id>/queries/count?api_key=<key>&event_collection=pageview&timezone=UTC&timeframe=this_14_days
		return 1; // Returns {"result":170}
	}