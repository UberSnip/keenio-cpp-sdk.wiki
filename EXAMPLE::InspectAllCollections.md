## [Example - Inspect a single project](https://keen.io/docs/api/#inspect-a-single-project)

	#pragma once

	#include "KEENIOSDK_CLIENT.h"

	int main(int argc, char* argv){
		//CREATE NEW KEENIO CLIENT INSTANCE
		KEENIO_CLIENT* kCLIENT = new KEENIO_CLIENT();

		//SET THE REQUEST URL TO PROJECT
		kCLIENT->kHTTP.reqURL = "https://api.keen.io/3.0/projects/PROJECT_ID/events";

		//ADD MINIMAL HTTP HEADERS
		kCLIENT->kHTTP.addDefHeaders();

		//ADD api_key parameter
		kCLIENT->kHTTP.addParam("api_key", "<read_key>");

		//PRINT KEENIO RESPONSE
		printf("KeenIO Response: %s", (char*)kCLIENT.body.c_str());
	}