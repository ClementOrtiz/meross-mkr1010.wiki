This library allows to send frame over the network.<br/>
It also had a specific function that send "Meross formatted frame".<br/>


## Constructors
This library contains 2 constructors.<br/>
One simple with only an `IPAddress` parameter, that store the IP, used when further function is called as `sendJsonRequest()`.<br/>

Second one contains 4 parameters needed when you want to send frame to a Meross plug.<br/>
The `IPAddress` is still needed, but also :
- merossFrom
- merossMsgId
- merossSign

Thoses 3 parameters are `String` that are retrieve from "sniffed Meross frame". See [Retrieving Meross' plug frame from an Ubuntu OS](https://github.com/ClementOrtiz/meross-mkr1010/wiki/Retrieving-Meross'-plug-frame-from-an-Ubuntu-OS) for more informations about sniffing this frame.<br/>

## sendJsonRequest()
This is the simpliest function about sending something.<br/>
It takes 2 parameters that are :
- jsonData : A String that contains the text that will be send to the server. Obviously a Json formatted text that will be put in `body` of the HTTP `POST` command that will be send.
- response : a String previously instanciated that will be populated with the response of the server after we've send it a request.

Some error management is also engaged. 
- REQUEST_CONNECTION_FAILED : when the library can't reach the server defined in the IPAddress given in constructor. When, for example, the host is down or the IP is wrong.
- REQUEST_TIMEOUT_RESPONSE : When the host take to much time to respond (5s).
- REQUEST_OK : returned when all is ok.


## sendSwitchWithMerossJson()
This function is declined with 1 or 2 parameters if you need a response or not.<br/>
First parameter is a boolean that indicates if you want to send a ON query (true) or a OFF query (false).<br/>
Second optionnal parameter is a String, previoulsy initialised, that will contains what the host return when it received the query.<br/>
As this function is made to send a Meross Json formatted query. it call a private function `preparePayLoad()` that generate this json with given token of Meross frame.<br/> 
Then previous `sendJsonRequest()` is called.
