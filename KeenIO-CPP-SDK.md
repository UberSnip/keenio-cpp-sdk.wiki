## KEENIO_HTTP : HTTP sockets handler

## KEENIO_CLIENT : KeenIO http_client

## KEENIO_HTTP::reqURL : Request url

## Setting Keys;

	KEENIO_CLIENT kCLIENT; //KEENIO CLIENT -- Required / Base

There are two ways to set your keys. The easiest, and most recommended way is to simply browse the class KEENIO_HTTP, and set the keys respectively

	string _writeKey = "cdb8c4e78721169c3dc475c8d417c6038427913cf21b6785d01b27eb1cb55093f01f40d4e72199120ba88cbb1c1a787c786c001cb12d3a54dc5b5b0d69296db93943eb83f3b73990dba14f91f325f9771d0bf336d4415f219ae6345e1fb61690";

	string _readKey = "e415c20339feba31336ddce0623be502b629716d30fb8c2de930c97683613f189239f29ecb1ee2aef2f7bc96f7b06d45ab3fd6aea5a221ff4cc3dc612dd3062c7536a97d2cabf469ff386e4a750e59f82e50b8f9699a88015585d35cc65abb70";

	string _masterKey = "436D4D2EF7282BA17F712515ED39224F0439F892CDAA81D05437DB7137BB2D9C";


Additionally, you can reset the keys at any time.
	
	kCLIENT->kHTTP->masterKey("<master_key>");
	
	kCLIENT->kHTTP->readKey("<read_key>");
	
	kCLIENT->kHTTP->writeKey("<write_key>");


## Adding headers
	
	kCLIENT->kHTTP.addHeader("User-Agent", "Carrots/KeenIO HTTP-1.0");


## Adding query params
	
	kCLIENT->kHTTP.addParam("api_key", kHTTP._masterKey);
	kCLIENT->kHTTP.addParam("timeframe", "this_14_days");

	//QUERY URL:: https://api.keen.io/3.0/projects/<project_id>/queries/count?api_key=mykey&timeframe=this_14_days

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