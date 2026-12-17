


# lib_SAML

This is the Back end part of the Convertigo SAMLv2 Connector. The Connector works with the front-end part available here :  https://github.com/convertigo/c8oprj-lib-saml-ui-ngx

## Symbols

|Name           				|  Mandatory |Usage
----------------------------|------------|---------
|lib_SAML.cert				| No | The X.509 certificate used to sign AuthnRequests. Accepts PEM or Base64, multiline or single-line, with actual, escaped, or XML-encoded line breaks. |
|lib_SAML.key.secret 		| No | The matching PKCS#8 RSA private key. Accepts PEM or Base64, multiline or single-line, with actual, escaped, or XML-encoded line breaks. |
|lib_SAML.IdpSSOServiceURL  | Yes | The Idp's Service URL  |
|lib_SAML.SPEntityID | Conditional | Default SP EntityID configured in the SAML IdP. When empty, select a hostname-specific symbol. |
|lib_SAML.SPEntityID.`<hostname>` | Conditional | SP EntityID associated with the calling application's hostname (e.g. host1.example.org), in lowercase, without scheme, port or path. Required when the default EntityID is empty. |
|lib_SAML.NameIDFormat      | No | The SAML NameIDPolicy format requested from the IDP. Defaults to urn:oasis:names:tc:SAML:2.0:nameid-format:transient. |

## Configuring

Configure **lib_SAML.IdpSSOServiceURL** and either a default **lib_SAML.SPEntityID** or hostname-specific EntityIDs.

For multiple public hosts, leave **lib_SAML.SPEntityID** empty and define symbols such as **lib_SAML.SPEntityID.host1.example.org** and **lib_SAML.SPEntityID.host2.example.org** in the administration console. Each value must exactly match the SP EntityID registered at the IdP. These dynamically read symbols must be created explicitly; they are not automatically discovered as static project references.

When **lib_SAML.SPEntityID** is nonempty, its value takes precedence over hostname-specific symbols. Otherwise, the hostname is automatically determined from the calling application, and the SP EntityID is read from the corresponding symbol. For example, host1.example.org uses **lib_SAML.SPEntityID.host1.example.org**. If the hostname cannot be determined or the corresponding symbol is missing or empty, authentication cannot be started. Existing authenticated SAML sessions are unchanged.

Each EntityID must have its correct public ACS return URL registered at index 0 at the IdP.

## Signing AuthnRequest
If you need to Sign your SAML AuthnRequest, provide a certificate and its matching PKCS#8 RSA private key through the symbols defined above.
Both symbols accept a complete PEM value with BEGIN/END markers or the Base64 payload alone. Values may be multiline or single-line. Actual line breaks, literal `\n` or `\r\n` sequences, and XML newline entities are normalized automatically.
To generate a certificate and private key you can use openssl commands :

```
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out certificate.key
openssl req     -key certificate.key -new -x509 -days 3000 -out certificate.crt
```
This will ask you some questions :

```
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:
Email Address []:
```

Be sure to enter for 'Common name' the same entity ID you configured in your IDP's SAML configuration.

Not configuring the **lib_SAML.cert** and **lib_SAML.key.secret** symbols will result in issuing unsigned AuthnRequests.



For more technical informations : [documentation](./project.md)

- [Installation](#installation)
- [Rest Web Service](#rest-web-service)
    - [Mappings](#mappings)
        - [/SAML](#saml)
            - [Operations](#operations)
                - [PostOperation](#postoperation)


## Installation

1. In your Convertigo Studio click on ![](https://github.com/convertigo/convertigo/blob/develop/eclipse-plugin-studio/icons/studio/project_import.gif?raw=true "Import a project in treeview") to import a project in the treeview
2. In the import wizard

   ![](https://github.com/convertigo/convertigo/blob/develop/eclipse-plugin-studio/tomcat/webapps/convertigo/templates/ftl/project_import_wzd.png?raw=true "Import Project")
   
   paste the text below into the `Project remote URL` field:
   <table>
     <tr><td>Usage</td><td>Click the copy button at the end of the line</td></tr>
     <tr><td>To contribute</td><td>

     ```
     lib_SAML=git@github.com:convertigo/c8oprj-lib-saml.git:branch=8.0.0
     ```
     </td></tr>
     <tr><td>To simply use</td><td>

     ```
     lib_SAML=git@github.com:convertigo/c8oprj-lib-saml/archive/8.0.0.zip
     ```
     </td></tr>
    </table>
3. Click the `Finish` button. This will automatically import the __lib_SAML__ project


## Rest Web Service

### Mappings

#### /SAML

The POST SAML Endpoint

##### Operations

###### PostOperation

**Parameters**

<table>
<tr>
<th>name</th><th>comment</th>
</tr>
<tr>
<td>RelayState</td><td>The SAML relaystate Value</td>
</tr>
<tr>
<td>SAMLResponse</td><td>The SAML Token</td>
</tr>
</table>



