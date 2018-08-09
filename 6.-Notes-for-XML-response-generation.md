### Notes for generating the XML response for the requests sent by the calendar client
The ecalendar app uses [this](https://github.com/willemdj/erlsom) XML generator for creating the responses and this is the documentation for the implementation in the `ecalendar_xmlparse` module.

#### Parsing the request
The parser first needs a Model based on which it can create the XML, the Model can be created from the `.xsd` files found in the `priv/` folder. The parser calls the `erlsom:compile_xsd_file/2` function on the `caldav.xsd` file with `ns2.xsd` included.

#### Creating the request list
After parsing the request body we get a tuple of tuples in which each tuple is an XML tag and it's components from the request. The request list is created by mapping `filterfunction/1` on each tuple.

*Note:* Each tuple contains the following, first element is an atom which is the tag name, second is an emtpy list and the attributes and the child tags come after

#### Choosing the response type
The module chooses which response to give based on the first element of the request list, but in the case of PROPFIND request there are 2 different ones. We differ these by checking if they ask for `resourcetype` or `'supported-report-set'`.

#### Creating the response data structure
After choosing the response type the parser generates the tuple of tuples containing the data sent back to the client. Now the parser just need to call the `erlsom:write/2` function with the first parameter being the response tuple and the second is the Model, which returns the response body as binary.