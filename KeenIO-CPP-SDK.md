## KEENIO_HTTP : HTTP sockets handler

## KEENIO_CLIENT : KeenIO http_client

## KEENIO_HTTP::reqURL : Request url

## Setting HTTP_METHOD : GET, POST | Default=GET

	kCLIENT->method(KEENIO_HTTP_GET);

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

## Adding Base64Encoded params

When sending data to keen, it is important to Base64Encode the data. We handle this automatically for you! Instead of `addParam`, use `addDataParam` like so.

	int sendData(){
		KEENIO_CLIENT* kCLIENT = new KEENIO_CLIENT();
		kCLIENT->kHTTP.reqURL = "https://api.keen.io/3.0/projects/PROJECT_ID/events";
		kCLIENT->kHTTP.addDefHeaders();

		kCLIENT->kHTTP.addParam("api_key", "<master_key>");

		string dataParam[2] = { "app_event", "xLAUNCH" };
		kCLIENT->kHTTP.addDataParam("data", dataParam);
		kCLIENT->method(KEENIO_HTTP_GET);
		kCLIENT->request(kCLIENT->kHTTP);

		printf(kCLIENT->body.c_str());
	
		return 1;
	}

========================================================================
    Complete example
========================================================================

	#pragma once
	#include "KEENIO_SDK.h"

	// SEND DATA TO KEENIO
	//EVENT = app_event, DATA = 'xLAUNCH' Base64Encoded
	int sendData(){
		KEENIO_CLIENT* kCLIENT = new KEENIO_CLIENT();
		kCLIENT->kHTTP.reqURL = "https://api.keen.io/3.0/projects/PROJECT_ID/events";
		kCLIENT->kHTTP.addDefHeaders();

		kCLIENT->kHTTP.addParam("api_key", "<master_key>");

		string dataParam[2] = { "app_event", "xLAUNCH" };
		kCLIENT->kHTTP.addDataParam("data", dataParam);
		kCLIENT->method(KEENIO_HTTP_GET);
		kCLIENT->request(kCLIENT->kHTTP);

		printf(kCLIENT->body.c_str());
	
		return 1;
	}

	int main() {
		KEENIO_QUERYLANGUAGE::KEENIO_QUERY* keenQL = new KEENIO_QUERYLANGUAGE::KEENIO_QUERY();
		keenQL->KEY("<write_key>");
		keenQL->QueryExec(".export=example_exp.txt extraction pageview({$PROJECT_ID}) event_collection=pageview timezone=UTC timeframe=this_100_days if keen.id>0 && path<>'//'");

		printf("---QUERY REQUEST---\n%s", (char*)keenQL->ProcessQuery().c_str());
	
	
		KEENIO_CLIENT* kCLIENT = new KEENIO_CLIENT();
		kCLIENT->kHTTP.reqURL = "https://api.keen.io/3.0/projects/PROJECT_ID/events";
		kCLIENT->kHTTP.addDefHeaders();

		kCLIENT->kHTTP.addParam("api_key", "<read_key>");
		kCLIENT->kHTTP.addParam("event_collection", "pageview");
		kCLIENT->kHTTP.addParam("timezone", "UTC");
		kCLIENT->kHTTP.addParam("timeframe", "this_14_days");

		kCLIENT->method(KEENIO_HTTP_GET);
		kCLIENT->request(kCLIENT->kHTTP);

		printf(kCLIENT->body.c_str());
	
		sendData();
	
		return 0;
	}