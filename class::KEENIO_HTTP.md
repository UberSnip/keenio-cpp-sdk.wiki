# KeenIO C++ Client - Class Overview

#### Variables
	//PRIVATE VARIABLES
	string _writeKey = "<key>"; // MANDATORY!
	string _readKey = "<key>"; // MANDATORY!
	string _masterKey = "<key>"; // MANDATORY!

	//PUBLIC VARIABLES
	string bodyRequest; // REQUEST URL STRING IS STORED HERE
	string reqURL; // REQUEST URL or API URL

	map<string, string> _headers; // Stores headers

	map<string, string> _params; // Stores parameters


#### Functions

	bool is_base64(unsigned char c);
	std::string base64_encode(unsigned char const* bytes_to_encode, unsigned int in_len)
	std::string base64_decode(std::string const& encoded_string)
	void addDefHeaders(void);
	string masterKey(string key = "")
	string writeKey(string key = "")
	string readKey(string key = "")
	void addHeader(string head, string content)
	void addParam(string head, string content)
	string headers();
	string params();

---

Check URL's for Base64 encoding

	static inline bool is_base64(unsigned char c); 

Encode a string to Base64
	std::string base64_encode(unsigned char const* bytes_to_encode, unsigned int in_len)

Decode a string from Base64

	std::string base64_decode(std::string const& encoded_string)

Add default headers to WinSock request

	void addDefHeaders(void);

GET or SET keys accordingly: master, write, read

	string masterKey(string key = "")
	string writeKey(string key = "")
	string readKey(string key = "")

Add header to request

	void addHeader(string head, string content)

Add parameter to request

	void addParam(string head, string content)

Return headers as WinSock request string

	string headers();

Convert param map to URL string

	string params();