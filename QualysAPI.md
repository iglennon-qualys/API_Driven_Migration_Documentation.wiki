
This is a helper class to make API calls to a single Qualys subscription and to process responses

```text
NAME
    QualysAPI

CLASSES
    builtins.object
        QualysAPI

    class QualysAPI(builtins.object)
     |  QualysAPI(svr='', usr='', passwd='', proxy='', enableProxy=False, debug=False)
     |
     |  Class to simplify the making and handling of API calls to the Qualys platform
     |
     |  Class Members
     |  =============                                                                                                                                                                                                                                  
     |
     |  server          : String  : The FQDN of the API server (with https:// prefix)
     |  user            : String  : The username of an API user in the subscription
     |  password        : String  : The password of the API user
     |  proxy           : String  : The FQDN of the proxy server to be used for connections (with https:// prefix)
     |  debug           : Boolean : If True, will output debug information to the console during member function execution
     |  enableProxy     : Boolean : If True will force connections via the proxy defined in the 'proxy' class member
     |  callCount       : Integer : The number of API calls made during the life of the API object
     |
     |  Class Methods
     |  =============
     |
     |  __init__(svr, usr, passwd, proxy, enableProxy, debug)
     |
     |      Called when an object of type QualysAPI is created                                                                                                                                                                                         
     |
     |          svr         : String  : The FQDN of the API server (with https:// prefix).
     |                                  Default value = ""
     |
     |          usr         : String  : The username of an API user in the subscription.
     |                                  Default value = ""
     |
     |          passwd      : String  : The password of the API user.
     |                                 Default value = ""
     |
     |          proxy       : String  : The FQDN of the proxy server to be used for connections (with https:// prefix)
     |                                  Default value = ""
     |
     |          enableProxy : Boolean : If True, will force connections made via the proxy defined in the 'proxy' class
     |                                  member                                                                                                                                                                                                         
     |                                  Default value = False
     |
     |          debug       : Boolean : If True, will output debug information to the console during member function
     |                                  execution
     |                                  Default value = False
     |
     |  podPicker(pod)
     |
     |      Convert a POD string to an API URL
     |
     |          pod         : String  : The Qualys Pod code ('US01', 'US02', 'US03', 'US04', 'UK01', 'EU01', 'EU02',
     |                                                       'AE01', 'AU01', 'CA01' or 'IN01')
     |
     |  makeCall(url, payload, headers, retryCount)
     |                                                                                                                                                                                                                                                 
     |      Make a Qualys API call and return the response in XML format as an ElementTree.Element object
     |
     |          url         : String  : The full URL of the API request, including any URL encoded parameters
     |                                  NO DEFAULT VALUE, REQUIRED PARAMETER
     |
     |          payload     : String  : The payload (body) of the API request
     |                                  Default value = ""
     |
     |          headers     : Dict    : HTTP Request headers to be sent in the API call
     |                                  Default value = None
     |
     |          retryCount  : Integer : The number of times this call has been attempted.  Used in rate and concurrency
     |                                  limit handling, not intended for use by users
     |                                  Default value = 0
     |                                                                                                                                                                                                                                                 
     |      Example :
     |          api = QualysAPI(svr='https://qualysapi.qualys.com',
     |                          usr='username',
     |                          passwd='password',
     |                          proxy='https://proxy.internal',
     |                          enableProxy = True,
     |                          debug=False)
     |
     |          fullurl = '%s/full/path/to/api/call' % api.url
     |
     |          api.makeCall(url=fullURL, payload='', headers={'X-Requested-With': 'python3'})
     |
     |  Methods defined here:
     |
     |  __init__(self, svr='', usr='', passwd='', proxy='', enableProxy=False, debug=False)                                                                                                                                                            
     |      Initialize self.  See help(type(self)) for accurate signature.
     |
     |  makeCall(self, url, payload='', headers=None, retryCount=0, method='POST', returnwith='xml')
     |
     |  podPicker(pod: str)
     |
     |  ----------------------------------------------------------------------

```