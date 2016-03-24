## KEENIO_HTTP : HTTP sockets handler

## KEENIO_CLIENT : KeenIO http_client

## KEENIO_HTTP::reqURL : Request url

## Setting HTTP_METHOD : GET, POST

	kCLIENT->method(KEENIO_HTTP_GET); //Required

## Setting keys;

	KEENIO_CLIENT kCLIENT; //KEENIO CLIENT -- Required / Base


There are two ways to set your keys. The easiest, and most recommended way is to simply browse the class KEENIO_HTTP, and set the keys respectively

	string _writeKey = "";

	string _readKey = "";

	string _masterKey = "";


Additionally, you can reset the keys at any time.
	
	kCLIENT->kHTTP->masterKey("<master_key>");
	
	kCLIENT->kHTTP->readKey("<read_key>");
	
	kCLIENT->kHTTP->writeKey("<write_key>");

## Getting keys;

	kCLIENT->kHTTP._masterKey //master key
	kCLIENT->kHTTP._writeKey //write key
	kCLIENT->kHTTP._readrKey //read key

## Adding headers
	
	kCLIENT->kHTTP.addHeader("User-Agent", "Carrots/KeenIO HTTP-1.0");


## Adding query params

We use `void kCLIENT->kHTTP->addParam(string head, string content);` to set url parameters. Simply put, it will append the parameter to a URL which is used to extract KeenIO's data.
	
	kCLIENT->kHTTP.addParam("api_key", kHTTP._masterKey);
	kCLIENT->kHTTP.addParam("timeframe", "this_14_days");

Would generate the following URL: [https://api.keen.io/3.0/projects/<project_id>/queries/count?api_key=mykey&timeframe=this_14_days](http://ubersnip.net/)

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