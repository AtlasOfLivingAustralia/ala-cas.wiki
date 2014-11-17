###Introduction
The ALA has deployed the [Central Authentication Service](http://www.jasig.org/cas) (version 3.4.2) to provide single sign-on authentication for ALA applications.

A Java web application integrates with CAS by configuring a series of context-params and filters in the application's [web.xml](https://github.com/AtlasOfLivingAustralia/ala-cas/blob/master/src/main/webapp/WEB-INF/web.xml). See [CAS Java  Client v3.1](https://wiki.jasig.org/display/CASC/Configuring+the+JA-SIG+CAS+Client+for+Java+in+the+web.xml) for details.

If you are impatient go to the sample web.xml code [bellow](#example-web.xml-configuration).

###CAS Client for Java
Integrating a Java webapp with CAS requires declaring three filters in the order listed (below) in the app's deployment descriptor  (web.xml),  To provide a finer control over which URIs are subject to the CAS client filters we have provided a URIFilter that uses a list of regular expression patterns to determine the URIs to be authenticated.

1. [Authentication Filter](#authentication-filter)
2. [Ticket Validation Filter (choice of 2)](#ticket-validation-filter)
3. [HttpServletRequestWrapper Filter](#httpservletrequestwrapper-filter)

Diagrams courtesy of [Aubry, Mathieu and Marchal](http://www.esup-portail.org/consortium/espace/SSO_1B/cas/eunis2004/cas-eunis2004-article.pdf).

####Authentication Filter
The Authentication filter determines whether the application user is authenticated or not.  This filter redirects to the CAS server and if the user is not authenticated the CAS login page is rendered.  If the entered credentials (id & password) are valid CAS redirects back to the client application. When the user is authenticated CAS creates a Ticket Granting Cookie (TGC) which is sent to the browser. If the user is already authenticated then the CAS server transparently redirects back to the calling application.  
![Alt text](https://raw.githubusercontent.com/AtlasOfLivingAustralia/ala-cas/gh-pages/images/00-CAS-Authentication.png)

The TGC is secure (only transmitted to the CAS server via SSL) and opaque (contains no user information).  The TGC's name is CASTGC and expires either when the user's browser is closed or after 3 months if the "Remember Me" option was selected on the Login page.  
When the CAS server redirects an authenticated user to the calling service (application) a Service Ticket is delivered as a URI parameter.  The ST is an opaque one-time ticket that is valid only for the calling application for a short period.  
![Alt text](https://raw.githubusercontent.com/AtlasOfLivingAustralia/ala-cas/gh-pages/images/01-CAS-Redirection.png)

The default behaviour of rendering the CAS login page (if not authenticated) can be disabled by declaring the init-parameter `gateway=true`. Gateway mode enables the application to make authenticating optional with the provision of a login link. The format of the login URL is `https://auth.org.au/cas/login?service=<serviceURL>` where serviceURL is the URL of the application web page containing the login link that CAS uses to redirect back to the app.

####Ticket Validation Filter
The Ticket Validation Filter validates the Service Ticket via an HTTP request to the CAS server and receives properties of the authenticated user in response.  
![Alt text](![Alt text](https://raw.githubusercontent.com/AtlasOfLivingAustralia/ala-cas/gh-pages/images/02-CAS-ST-Validation.png)

There are 2 validation filters provided by the CAS Java client:
* `Cas20ProxyReceivingTicketValidationFilter`
* `Saml11TicketValidationFilter`

The first uses a simple XML response developed for CAS version 2.0 while the second uses a Security Assertion Markup Language (SAML v1.1) SOAP response.  
Both filters work in a simple web app but when trying to configure the Biocache application with the SAML filter there was a conflict with SAX parser dependencies used by the CAS Java client and those of the Biocache app. I recommend using the CAS 2.0 filter for its simplicity.

####HttpServletRequestWrapper Filter
The HttpServletRequestWrapper Filter wraps the normal HttpServletRequest with a wrapper that overrides the following methods to provide data from the CAS Assertion:  
**getUserPrincipal()**  
Returns a `org.jasig.cas.client.authentication.AttributePrincipal` that implements `getAttributes()` that returns user attributes as a Map of key/value pairs. Attribute keys currently returned are:  
* email
* authority
* firstname
* lastname

**getRemoteUser()**  
Returns the authenticated user's ID or null if not authenticated.

**isUserInRole(String role)**  
Returns true if the specified role is in the user's authority attribute.

####URI Filter
Optional meta filter that provides filtering based on URI patterns that require authentication (and thus redirection) to the CAS server. There are 3 possible filter configurations and these filtering criteria are applied in the following order:

|Criterion        |context-param            |Required|Description|
|:----------------|:------------------------|:-------|:----------|
|URI exclusion    |uriExclusionFilterPattern|No      |URIs that should not be subject to CAS authentication|
|URI inclusion    |uriFilterPattern         |No      |URIs that are to be subject to CAS authentication    |
|Only if logged in|authenticateOnlyIfLoggedInFilterPattern|No|URIs that should be subject to CAS authentication only if logged in (indicated by the presence of the ALA-Auth cookie)|
The list of URI patterns is specified as a comma delimited list of regular expressions in a `<context-param>`.

###Example web.xml configuration
```xml
<!-- CAS Authentication related properties -->
    <context-param>
        <!-- Parameter used by CAS filters -->
        <param-name>serverName</param-name>
        <param-value>http://biocache.ala.org.au</param-value>
    </context-param>

    <context-param>
        <param-name>casServerName</param-name>
        <param-value>https://auth.ala.org.au</param-value>
    </context-param>

    <context-param>
        <param-name>uriFilterPattern</param-name>
        <param-value>/, /occurrences/\d+, /occurrences/search, /explore/your-area</param-value>
    </context-param>

    <!-- CAS Authentication Service filters -->
    <filter>
        <filter-name>CAS Authentication Filter</filter-name>
        <filter-class>au.org.ala.cas.client.UriFilter</filter-class>
        <init-param>
            <param-name>filterClass</param-name>
            <param-value>org.jasig.cas.client.authentication.AuthenticationFilter</param-value>
        </init-param>
        <init-param>
            <param-name>casServerLoginUrl</param-name>
            <param-value>https://auth.ala.org.au/cas/login</param-value>
        </init-param>
        <init-param>
            <param-name>gateway</param-name>
            <param-value>true</param-value>
        </init-param>
    </filter>

    <filter>
        <filter-name>CAS Validation Filter</filter-name>
        <filter-class>au.org.ala.cas.client.UriFilter</filter-class>
        <init-param>
            <param-name>filterClass</param-name>
            <param-value>org.jasig.cas.client.validation.Cas20ProxyReceivingTicketValidationFilter</param-value>
        </init-param>
        <init-param>
            <param-name>casServerUrlPrefix</param-name>
            <param-value>https://auth.ala.org.au/cas</param-value>
        </init-param>
    </filter>

    <filter>
        <filter-name>CAS HttpServletRequest Wrapper Filter</filter-name>
        <filter-class>au.org.ala.cas.client.UriFilter</filter-class>
        <init-param>
            <param-name>filterClass</param-name>
            <param-value>au.org.ala.cas.client.AlaHttpServletRequestWrapperFilter</param-value>
        </init-param>
    </filter>

    <filter-mapping>
        <filter-name>CAS Authentication Filter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <filter-mapping>
        <filter-name>CAS Validation Filter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <filter-mapping>
        <filter-name>CAS HttpServletRequest Wrapper Filter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
```

###Maven configuration
```xml
    <!--  Central Authorisation Service (CAS) client -->
    <dependency>
        <groupId>org.jasig.cas.client</groupId>
        <artifactId>cas-client-core</artifactId>
        <version>3.1.11</version>
        <type>jar</type>
        <scope>compile</scope>
    </dependency>
    <dependency>
        <groupId>au.org.ala</groupId>
        <artifactId>ala-cas-client</artifactId>
        <version>1.0-SNAPSHOT</version>
        <type>jar</type>
        <scope>compile</scope>
    </dependency>
```