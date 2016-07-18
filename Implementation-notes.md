# Server Configuration
If **Tomcat** server is used:

1. It is necessary to add the following attribute to the **Connector** element(-s) of **server.xml**:
    
    `parseBodyMethods="POST, PUT"`

    This tells Tomcat to treat PUT requests like POST requests with respect to parsing the body.