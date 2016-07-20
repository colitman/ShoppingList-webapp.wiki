# Server Configuration
If **Tomcat** server is used:

1. It is necessary to add the following attribute to the **Connector** element(-s) of **server.xml**:
    
    `parseBodyMethods="POST, PUT"`

    This tells Tomcat to treat PUT requests like POST requests with respect to parsing the body.
    
    `<Connector connectionTimeout="20000" port="8080" protocol="HTTP/1.1" redirectPort="8443" parseBodyMethods="POST,PUT"/>`
    
    `<Connector SSLEnabled="true" clientAuth="false" keystoreFile="${user.home}/.keystore" keystorePass="qwerty" maxThreads="150" port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https" secure="true" sslProtocol="TLS" parseBodyMethods="POST,PUT" />`
2. SSL port configuration - https://tomcat.apache.org/tomcat-8.0-doc/ssl-howto.html