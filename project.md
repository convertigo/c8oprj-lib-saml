
# ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/core/images/project_color_16x16.png?raw=true "Project") lib_SAML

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


<details><summary><span style="color:DarkGoldenRod"><i>Connectors</i></span></summary><blockquote><p>


## ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/connectors/images/sqlconnector_color_16x16.png?raw=true "SqlConnector") void

void connector, replace or don't use it

<details><summary><span style="color:DarkGoldenRod"><i>Transactions</i></span></summary><blockquote><p>


### ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/transactions/images/sqltransaction_color_16x16.png?raw=true "SqlTransaction") void

does nothing
</p></blockquote></details>
</p></blockquote></details>

<details><summary><span style="color:DarkGoldenRod"><i>Sequences</i></span></summary><blockquote><p>


<details><summary><b>Authentiticate</b> : This sequence is called by th IDP with a SAMLResponse Token</summary><blockquote><p>


## ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/sequences/images/genericsequence_color_16x16.png?raw=true "GenericSequence") Authentiticate

This sequence is called by th IDP with a SAMLResponse Token. 

<span style="color:DarkGoldenRod">Variables</span>

<table>
<tr>
<th>
name
</th>
<th>
comment
</th>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/variables/images/variable_color_16x16.png?raw=true "  alt="RequestableVariable" >&nbsp;RelayState
</td>
<td>
An opaque value relayed by the IDP. In our case, the App's URL to be redirected when Auth is done
</td>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/variables/images/variable_color_16x16.png?raw=true "  alt="RequestableVariable" >&nbsp;SAMLResponse
</td>
<td>
The SAMLresponse Token base64 encoded
</td>
</tr>
</table>

</p></blockquote></details>

<details><summary><b>CheckSAMLToken</b> : Checks if the session is already SAML authenticated and if not computes a SAML AutnRequest</summary><blockquote><p>


## ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/sequences/images/genericsequence_color_16x16.png?raw=true "GenericSequence") CheckSAMLToken

Checks if the session is already SAML authenticated and if not computes a SAML AutnRequest

<span style="color:DarkGoldenRod">Variables</span>

<table>
<tr>
<th>
name
</th>
<th>
comment
</th>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/variables/images/variable_color_16x16.png?raw=true "  alt="RequestableVariable" >&nbsp;CallingApplicationURL
</td>
<td>
The URL we should redirect to when Auth is completed
</td>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/variables/images/variable_color_16x16.png?raw=true "  alt="RequestableVariable" >&nbsp;SAMLEntityId
</td>
<td>
Explicit/default SP EntityID. When empty, resolve lib_SAML.SPEntityID.<hostname> from CallingApplicationURL.
</td>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/variables/images/variable_color_16x16.png?raw=true "  alt="RequestableVariable" >&nbsp;SAMLSsoServiceURL
</td>
<td>
The IDP service URL
</td>
</tr>
</table>

</p></blockquote></details>

<details><summary><b>GenerateAuthnRequest</b> : Utility to compute an AuthnRequest</summary><blockquote><p>


## ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/sequences/images/genericsequence_color_16x16.png?raw=true "GenericSequence") GenerateAuthnRequest

Utility to compute an AuthnRequest. It can be signed when symbols lib_SAML.cert and lib_SAML.key.secret are defined. Certificate and private key values accept PEM or Base64, multiline or single-line.

<span style="color:DarkGoldenRod">Variables</span>

<table>
<tr>
<th>
name
</th>
<th>
comment
</th>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/variables/images/variable_color_16x16.png?raw=true "  alt="RequestableVariable" >&nbsp;IDPEntityID
</td>
<td>

</td>
</tr>
</table>

</p></blockquote></details>
</p></blockquote></details>

<details><summary><span style="color:DarkGoldenRod"><i>Rest Web Service</i></span></summary><blockquote><p>


## ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/core/images/urlmapper_color_16x16.png?raw=true "UrlMapper") UrlMapper



<details><summary><span style="color:DarkGoldenRod"><i>Mappings</i></span></summary><blockquote><p>


### ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/rest/images/pathmapping_color_16x16.png?raw=true "PathMapping") /SAML

The POST SAML Endpoint

<details><summary><span style="color:DarkGoldenRod"><i>Operations</i></span></summary><blockquote><p>


### ![](https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/rest/images/postoperation_color_16x16.png?raw=true "PostOperation") PostOperation



<span style="color:DarkGoldenRod">Parameters</span>

<table>
<tr>
<th>
name
</th>
<th>
comment
</th>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/rest/images/formparameter_color_16x16.png?raw=true "  alt="FormParameter" >&nbsp;RelayState
</td>
<td>
The SAML relaystate Value
</td>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/rest/images/formparameter_color_16x16.png?raw=true "  alt="FormParameter" >&nbsp;SAMLResponse
</td>
<td>
The SAML Token
</td>
</tr>
</table>


<span style="color:DarkGoldenRod">Responses</span>

<table>
<tr>
<th>
name
</th>
<th>
comment
</th>
</tr>
<tr>
<td>
<img src="https://github.com/convertigo/convertigo/blob/develop/engine/src/com/twinsoft/convertigo/beans/rest/images/operationresponse_color_16x16.png?raw=true "  alt="OperationResponse" >&nbsp;302-Response
</td>
<td>
Redirect
</td>
</tr>
</table>

</p></blockquote></details>
</p></blockquote></details>
</p></blockquote></details>
