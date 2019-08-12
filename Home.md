Welcome to the hello-world wiki!
What is an API?
API stands for Application Programming Interface. APIs represent an easy way to access data, services, and capabilities from other applications. While APIs have been around for a long time, new emerging technologies, combined with the explosion of data and services on the Internet, have made them much more relevant and powerful.

APIs save companies from custom-building every piece of software, or going through complicated and expensive integrations to get much-needed capabilities.

 
Who else uses APIs and how does it help them?
The most innovative companies on the planet are leveraging APIs to grow their businesses and stay ahead of the technology curve. Over 90% of Expedia’s revenues come via their APIs. Salesforce.com uses APIs to let their customers build powerful CRM applications, suited to their specific needs and at a fraction of the cost of custom development. Netflix and Amazon are leveraging the power and flexibility of microservices to support their customer base at such massive scale.

 
As an application developer, how will APIs help me?
U.S. Bank APIs will save developers a lot of time in finding and accessing the services and capabilities that we need to build for U.S. Bank's next ground-breaking application. Developers will spend less time finding the right person to talk to and more time coding. Everything developers need to get up and running is available right here. U.S. Bank APIs are designed to be easy to use, and require less time to figure out than legacy web services.

 
API Definitions
An API Definition Format is a means of defining the details of an API Interface. Developers familiar with SOAP services will be familiar with “WSDL” which is SOAP’s definition standard. Definition formats are critical for APIs because they allow developers to both manually and automatically understand and integrate your APIs with their programming languages, business systems, platforms, and CI/CD tools.

While many RESTful API definition formats exist, the OpenAPI Specification (formerly Swagger), has become the gold standard and should be leveraged by US Bank Developers. Every API should include a Swagger definition file. There are many tools that automate the creation of these Swagger files to make it easy on the developer.

Our internal Swagger editor is at http://swagger-editor-dev.us.bank-dns.com/ . This can be used to play with your swagger(YAML) file and modify it before going in for a design review.

Learn more about Swagger and OpenAPI Specification . 

 
Types of API
Application Programming Interface (API), has become synonymous with the REST architectural style which stands for Representational State Transfer. REST APIs are made over HTTP(s) and leverage the pre-existing HTTP standards such as HTTP Headers, HTTP Methods, URIs, Query string parameters, and body parameters.

As SOAP services have fallen out of favor for their verbosity, complexity, and parsing challenges within many operating systems and programming languages, REST has become the new standard for APIs.

US Bank Developers should create all APIs following the RESTful architectural style and guidelines laid out in this document.

 
API Categories
API categories	Business purpose	Benefit	Example
External-Public	
Granting Outside Access to US Bank Assets. As third-party development companies want to build a feature into their app that will allow US Bank customers to take advantage of a US Bank feature or function. 

 


This is the most open/ permissive kind of API allowed.

Extend customer reach
Stimulate innovation
Locations API
External-Partner	Granting Outside Access to US Bank Assets. Built for our external partners which requires a legal contract to be signed. 	
Increase revenue
Stimulate innovation
Account Aggregator API
External-Private	Granting Outside Access to US Bank Assets. APIs are consumed by US Bank owned applications that are sitting outside of our network.	
Stimulate innovation
Extend customer reach
Enhance customer experience
Mobile APIs
Internal-Common	APIs built internally and exposed internally to multiple consumers.	
Reduce development cost
Increase cross-divisional collaboration
Reduce cross-divisional duplication
Increase re-usability
Rate API being used internally

 

Access Management API

Internal-Private API (aka Internal API)	API is an interface that opens parts of an organization's backend data and application functionality for use by developers working within a team.	
Reduce development cost
non standard API
 

External-Public API
Visible on the Developer portal
Available on the external Apigee gateway
Has a "path to production" for any developer (no requirement to be a partner or affiliate)
To ensure that an API is easily understood and adopted by the external developer community, there are strict guidelines about the API design to ensure adoptability. There are also a number of deliverables required for launch:
Rich documentation available on the Apigee Developer portal
Sample code for developers to cut and paste
Sample code refers to the code that a developer writes in order to consume an API (including request variables and response variables). The code is generally made available in several of the most popular programming languages such as but not exclusively in Java and .NET
Reference app available on our open source github which shows how each of the published APIs can be put to real world use
Marketing content on the portal
A launch partner to help us co-market the API
External-Partner API
These APIs won’t be visible in the Apigee Developer Portal (to even see as part of the catalog of available APIs) until we specifically grant visibility permissions to user/partner.
Available on the Apigee external gateway
Available only to partners or affiliates
We treat Partner APIs similar to Public with the exception of production access requests. When an external developer requests production access for a Partner API, we verify that they are already a partner/affiliate - if they are not, we assist them with the approval process to become one. These APIs can only be used by U.S. Bank approved partners/affiliates. As these APIs are available on the Apigee Developer portal, we have the same requirements for launch as we do for Public APIs:
Rich documentation available on the Apigee Developer portal
Sample code for developers to cut and paste
Sample code refers to the code that a developer writes in order to consume an API (including request variables and response variables). The code is generally made available in several of the most popular programming languages such as but not exclusively in Java and .NET
Reference app available on our open source github which shows how each of the published APIs can be put to real world use
Marketing content on the portal
A launch partner to help us co-market the API
The other categories are also important. However, don't really need to be documented here. They will not show up in the Developer Portal.

 
Information Categories
Depending on what kind of data elements are being used in the APIs, the APIs will be classified as follows

Public : Company information authorized for release to the public;
Internal : Information generally available to U.S. Bancorp personnel, but not the public;
Confidential : Information available only on a need-to-know basis that if disclosed could cause significant damage to the corporation or its stakeholders (employees, customers, etc.);
Personal : Company’s most sensitive information that is subject to protection under laws, regulations, and contractual agreements. This information requires additional controls beyond those required for “Confidential Information”. Some people might call it 'Customer Confidential'.
For more details, please visit http://collaboratewithus.us.bank-dns.com/sites/infosec/gcr/portal/Knowledge%20Base/Data_Disclosure_Sensitivity_Guideline.pdf
 
General API Design Guidelines
Naming conventions
The name for your API should be carefully chosen so that it helps potential clients identify and understand the services provided. Your API will be created once but will be read and talked about many times. It is important that the name clearly communicates the purpose of the API. To that end here are some guidelines/suggestions for naming the API designs, common or private, that you create.

API names should use 'First Letter Capitalized Space Separated' Words
No punctuation or special characters should be used in the name of an API
No references to HTTP operations (GET, POST, PUT, DELETE) should be in the name
Don’t use CRUD operations (create, retrieve, update, remove, delete) in the name as well
Don’t use the words API or Service in the name as these are implied
The name should closely match the paths/URIs that the API design defines
The name should use nouns and not verbs to describe the resource that is being operated upon by the end points in the design.
API Name reflects the consumers perspective on how the product works.
category is used to classify the API into its respective category category occurs before the API Name.

API name would occur before the version.

https://host:port/category/APIname /version/resource/{resource-id}/sub-resource?{queryParameters}

An API design that has a single endpoint and is truly providing a function should be named using a verb phrase.
A functional resource doesn’t represent an actual object but, instead, does something to an object. A triggering Boolean that appears in the body of a functional request message should be named for the action that’s being taken:
reportAsFraud
verifyIdentity
stopPayment
Query Parameters and Body Properties: camelCaseWithLeadingLowercase
Resource names in the URI path should always be plural nouns
Use case driven: Design for your clients, not your data.
If the value of an element is a list or an array of independent, unordered values, the element’s name is plural.
Custom HTTP headers: Use the convention that is used widely in the industry.
In general, names mustn’t be abbreviated or truncated. Abbreviations can be acceptable only when its a well known industry term.
Acronyms are permitted when the acronym is more widely known than the full form of a word or phrase . Examples include "APR", "LTV", "FICO". When using acronyms, they should be all upper-case (for field names and API names).
lineOfBusiness, which should refer only to top level lines of business.
There are two types of Booleans, “stateful” and “triggering”.
Stateful Booleans
A “stateful” Boolean announces the state of an entity: isApproved, wasCardPresented. Stateful Boolean properties adhere to the entity: You can set them and retrieve them.

Stateful Boolean names are constructed as “verb+subject” where the most common verb is “is” (or “are” for plurals), and the subject is a state or attribute:

isDeceased
isInCollections
isCheckExpired (not hasCheckExpired, which implies possession)
areMultipleContactPointsAllowed

Triggering Booleans

A “triggering” Boolean kicks off a process or otherwise tells the API what to do (as opposed to telling the API the state of the resource).

Triggering Booleans appear most commonly (and probably exclusively) as:
Query parameters in a GET (includeDetails)
As body properties in the request message for a functional resource (reportDetails)
Triggering Boolean names are also constructed as “verb+subject”, but the verb draws from a much wider range of candidates. Note that for triggering Booleans, the verb is rarely “is/was/has”.
Query parameters.

A typical triggering Boolean that appears as a query parameter is formed as “include". You use "include" to tell the API what sort of information to include in the response. For example, if you have an API that, by default, returns summary information but you want to give the client the option of returning detailed info, you would implement a `includeDetails` query parameter

Numbers
A number of elements take numbers (integers) as part of their names. These elements come in two flavors: Idiomatic and rigorous.
On the idiomatic side, we have firstSixAccountNumber, lastFourAccountNumber, lastFourTaxId, and so on. The use of the integer in these properties isn’t technically rigorous. For example, lastFourAccountNumber, taken literally, means “here are the last four numbers on the card”, but that’s not the purpose of the element. The purpose is “here’s a portion of the card number that’s provided as a hint”. It doesn’t matter if it’s the last four, or first six, or first three, or whatever – the point is that it’s not the entire number, because we can’t transmit (or display, in some cases) the entire number for security reasons. We could have named the element something like cardNumberEndAsHint, but it’s useful to give the actual count of digits. Properties that use integers idiomatically spell out the name of the integer.
On the other hand, we have elements that use integers rigorously: pastDue30DaysCount, for example, means “the number of times this account has been past due for 30 days”. These elements are often presented in a series of tiers: pastDue30DaysCount, pastDue60DaysCount, pastDue90DaysCount. Here, the exact integer is significant. Properties that use integers rigorously use numeric characters.
Forbidden Terms
The following terms should be avoided when composing an element name:
Request
Response
Field
Element
Attribute
Property
Operation
Array
List
String
Integer
Boolean
Float
Body
Header
Data
URL
URI
Value Flavors
Amount
Examples:
Data Type: number
Description: A monetary quantity given in dollars and cents.
Examples: pastDueFeeAmount, balanceTransferAmount, paymentAmount
Balance

Data Type: number
Description: A monetary quantity that expresses the difference between debits and credits on an account. Names that use Balance don’t need to use Amount.
Examples: currentBalance, endingBalance, monthlyBalance
Code

Data Type: string
Description: A token that represents one of a bounded set of values that have intrinsic meaning.
Examples: productCode, statusCode
Count

Data Type: integer
Description: The number of items in a discrete set.
Examples: pastDueCount, failedAttemptCount, overLimitCount
Currency

Data Type: string
Description: A currency code field may be used in conjunction with a monetary amount for internationalization. The format should follow the ISO 4217 Standard. When appearing in a request, the definition should include an enum or lookup list to indicate the acceptable values.
Examples: currencyCode
Date and Time

Date and Time fields may be represented as Dates, Times, or Timestamps. Each should follow the ISO 8601 standard. The field description should include one of the descriptions below so the format is unambiguous.
All date/time fields must be returned in UTC time without an offset.
Date

Data Type: string
Description: Date parameters should reference one of the following descriptions:
A date expressed in ISO 8601 date format: “YYYY-MM-DD”.
A date expressed in ISO 8601 date format: “YYYY-MM”.
Examples: paymentDueDate, previousMembershipFeeDate, statementDate
2018-04-22Z
2018-04Z
Time

Data Type: string
Description: Time parameters should reference one of the following descriptions:
A time of day expressed in ISO 8601 time format: “hh:mm:ss”.
A time of day expressed in ISO 8601 time format: “hh:mm”.
Examples: bestCallTime
11:59:45Z
11:59Z
Timestamp

Data Type: string
Description: A point in time expressed in ISO 8601 format: “YYYY-MM-DDThh:mm:ssTZD”.
Examples: authorizationTimestamp
2018-04-22T11:59:45Z
Description

Data Type: string
Description: Human-readable text that explains the meaning of the attribute.
Examples: transactionDescription, productDescription, accountTypeDescription
Language

Data Type: string
Description: The langage code, used in Accept headers and some payloads, should follow a 5-character language tag format comprised of a 2-character ISO 639-1 language code and a 2-character ISO 3166 country code, delimited by a hyphen, e.g., “en-us”, “en-gb”, “zh-cn”. If appearing in a request payload or query parameter, the definition should include an enum or lookup list to indicate the acceptable values.
Examples: preferredLanguageCode, secondaryLanguageCode
Notes

Data Type: string
Description: Human-entered annotations that help explain an object or action.
Examples: transactionNotes, depositNotes, reportNotes
Number

Data Type: string
Description: A real world identifier of an entity (think “drivers license number”). Number values needn’t be numeric (again, think “drivers license number”). Number should not be used to mean a quantity; for quantities, use count (pastDuePaymentsCount, for example).
Examples: accountNumber, itemSequenceNumber. debitRoutingNumber
Percent

Data Type: number
Description: A percentage of some value. Percent is most often used to express a fee that’s computed as a percentage of some other amount. For example, a transfer fee can be imposed as a percentage of the amount of the transfer. Do not use Percent for interest rates – use Rate, instead.
Examples: transactionFeePercent, chargeOffPercent
Rate

Data Type: number
Description: Use only in the sense of “interest rate”.
Examples: longTermRate, initialRate
Paging, Sorting, Filtering, Field Limitation
When an API returns multiple results, it is important to provide paging, sorting, and filtering. In addition, many API response payloads contain more fields than the client application needs; with the increase of IoT devices calling APIs, it is critical to avoid wasting bandwidth or overloading the IoT devices with more data than they can handle. As such, allowing client applications to specifically declare which fields they want returned should be an option in RESTful APIs.

 

Usability
An integral aspect of the U.S. Bank Enterprise API Program is the emphasis on the usability of the APIs that are created and published. This document examines the elements and principles of API usability.

Elements of usability
Simplicity
A key component of API usability is simplicity, by which we mean the following:

Minimalist: An API should contain only as many components (query parameters, body properties, HTTP headers, and so on) as are needed to satisfy the target use cases. In particular, it’s not necessary to expose, in a response body, all of the fields that are brought out by the Integration Services that the API uses.
Intuitive: An API should be easy to understand and learn.
Non-proprietary: Although an API can use terms (including acronyms) that are well-known in the banking industry, it must never contain U.S. Bank jargon, gratuitous abbreviations (“info” for “information”, for example), references to back-end systems, or any of the other prohibited elements that are listed in the Information Architecture documentation.
Terminology: The API product team will publish a data dictionary to enforce consistency of standard banking terminologies. Development teams will be required to use the data dictionary as a reference when creating API resources and resource data to avoid ambiguity and a consistent user experience.
Hierarchy: Use hierarchies if a parent is required to qualify the context of the resource. If a hierarchical resource is required, try to avoid making it more than 3 levels deep, though this is a guideline and not a hard rule.
E.g.: /customers/{customerId}/accounts/{accountId}/transactions{transactionId}

Advocacy
Developer Advocacy: The learning curve for a developer who has no knowledge of U.S Bank backend systems should be short and painless. This means that when you’re designing an API, you should act as an advocate for the developer, rather than for the U.S. Bank engineer who will implement the code. If the design of an API will be easier for the developer to understand at the cost of increased engineering effort, that effort is almost always worth it.
Customer advocacy: You should also think about the APIs from a U.S. Bank customer’s perspective. The APIs that are published through the U.S Bank Enterprise API Developer Portal should reflect the information that U.S. Bank communicates to its customers through its products. Although customers never see the API, the API’s terms and structures should correspond, as much as possible, to the products that the customers use. This makes it easier for the client application developer to create a sensible UI.
Documentation and discoverability
Information about the U.S. Bank APIs should be accurate, complete, and intelligible, and it should be easy to find on the Portal. Application developers should be able to quickly navigate the U.S Bank Enterprise API Portal in order to find the information they need. This means that the organization of the Portal, and the documentation library within, must be clean and intuitive. The information that the developers discover must be complete; developers shouldn’t have to reach out to the API producers to understand how to use an API.
API’s request and response sample payload will be documented for the application developer to execute directly. This is a convenience for developers who would otherwise have to construct the requests themselves, and it enhances discoverability because it lets developers access related resources without having to figure out which API they should call.
How to impart usability
In this section, we’ll look at the things that API Producers should do to make the U.S. Bank APIs more usable.

Conform to the HTTP design standards:

APIs that leverage the semantics of the HTTP protocol have built-in advantages. Most important, application developers don’t need to read as much documentation or learn new standards in order to get up and running quickly. In addition, by conforming to HTTP semantics, the APIs will have a baseline consistency that will lower the learning curve for our API Producers.
Conform to U.S. Bank API conventions

It’s essential that API Producers follow the standards and conventions laid out in these Guidelines with regard to URL construction, information architecture, and HTTP semantics.
Design APIs for re-use across business topics

APIs should be applicable to a wide range of business uses, as opposed to single purpose APIs that support niche uses. For example, it was determined that the deposit accounts resource, which contains account details for demand-deposit accounts, could be re-used for checking and savings accounts. This decision was made without sacrificing any capabilities in that the distinction between checking and savings accounts is still apparent as an attribute of the resource, but the resource model itself is undifferentiated.
Design APIs for use across clients and channels

APIs should not be built for the needs of a specific client or channel unless it is a partner API. A goal of the U.S. Bank Enterprise API Program is to allow any client application to take advantage of any API. This will increase re-use as well as reduce future work and allow for more productive experimentation and testing of new and innovative applications built on a strong base of enterprise APIs. Partner APIs can leverage generic API implementation and extend their capability for the partner specific one.
Understand the enterprise perspective

One of the goals of the U.S. Bank Enterprise API Program is to present U.S. Bank’s capabilities as an enterprise, and not a collection of individual businesses that are loosely connected. To reflect this perspective, the API should present full abstractions of grouped business capabilities regardless of the separations that may exist in the infrastructure. One of the principles of this abstraction is that the API mustn’t refer to specific backend systems.
Governance

Governance of these objectives will be managed by the EASE Governance team. It is important that development teams engage with the API governance team and the API Product team early during the design and planning phases. The API product team will provide guidance on whether the API design meets the wider enterprise goals and conforms to the prescribed best practices. The Governance process flow will include a process to get APIs submitted, reviewed and on-boarded. Feedback from the API product team may result in changes to the underlying API before an API is prioritized for on-boarding. 
The importance of usability
Decouples the implementation from the interface

The important part here is that the interface represents ‘what’ the [API] can do but not ‘how’ it will do it, which is the actual implementation.
A critical principle of the U.S. Bank APIs is that they must represent the what and not the how. The implementations of U.S. Bank’s APIs could change over time, but as long as the business functionality remains the same. This allows for the proper decoupling of the backend implementation from the underlying business logic.
Encourages autonomy and innovation

When an API is easy to use, application developers will start using it to build new applications! It really is that simple. Usable APIs mean fewer dependencies and more autonomy for developers to build new applications. Developer autonomy increases the speed and efficiency of the application development ecosystem within U.S. Bank.
Broadens the opportunities for success

APIs that are easy to use not only attract more developers, these developers will have a broader range of interests and areas of expertise. As a result, the applications that they build will be more diverse, which will increase the portfolio of applications, the sources of revenue, and the opportunities for success.
HTTP Syntax
The Hyper Text Transfer Protocol (HTTP) is the protocol that’s used to power the U.S. Bank Enterprise API Program, all Web APIs, and the World Wide Web. What makes HTTP semantics relevant and vital to the Enterprise API Program is their relationship to the concept of a resource. Having a resource orientation as you dive into the topic of HTTP semantics will help clarify the purpose and usage of these items, and bring to light the reasons why these semantics are so important to follow.

Although the semantics have not changed between HTTP/1.1 and HTTP/2, HTTP/2 offers enhanced capabilities like multiplexed streams, header compression, server push, and binary protocol. Apigee currently supports HTTP/1.1 requests and responses with eventual support for HTTP/2.

If you’re not familiar with how HTTP messages are constructed, you should visit HTTP Message Example (6.6).

 
HTTP headers
HTTP headers carry metadata about the message that’s being sent or received by the client. Headers shouldn’t be used to transmit information about the resource that’s being addressed. Information about the resource can be found in the HTTP message body. The exception to this is the use of headers to convey identifiers for authenticated users (see Custom Headers below).

Accept
This is applicable to requests only. Lists the data formats, given as MIME types, that the client can accept in the body of the response. Multiple MIME type values are possible but we are discouraging it so that we can standardize. As a US Bank standard, we are asking the teams to use 'application/json' as the preferred format. If you need an exception, please contact EASE Governance team.

Example: Accept: application/json

In the above example, the client is telling the server that only responses with a content type of 'application/json' will be accepted. A server is not required to respond with the requested content-type if it does not have it available, but it should if possible.

 

Content-Type
The Content-Type entity header is used to indicate the media type of the resource in the body.
 

Example:

POST /deposits/accounts/1234567/customer-accounts HTTP/1.1
Content-Type: application/json
 

Location
This makes sense in the response only. The Location header indicates the location, represented as a URI, of a newly created resource. APIs that return 201 status code are expected to return the location of the resource.

Example:
         
HTTP/1.1  201 Created
Location: http://api.usbank.com/accounts/12345

 In the above example, the server has created a new resource, indicated by the 201 status code. The Location header provides the URI of the new resource.

 

Correlation-ID
Correlation-ID identifiers are used for logging and auditing. Everyone is expected to make Correlation-ID header and is mandatory unless there is a reason for not doing that and add it as an exception. If you need an exception, please reach out to EASE Governance team.

 

apiKey
This is a header that we need to pass on to Apigee. So, we are forced to use this format.

 
userId
This is a header that we need to pass on to Apigee. So, we are forced to use this format.

 

HTTP Methods
The U.S. Bank Enterprise API Program use the following HTTP methods:

GET retrieves the resource(s) specified by the request URI.
PUT replaces an entire existing resource instance with a new instance.
DELETE deletes a resource.
PATCH updates a part of a resource instance. We don't see this used as much. Instead we see PUT being used.
POST simply “does something” with the data that it’s passed. Typically, the thing it does is create an instance of the resource identified by the URI.
The following sections look at these verbs. For detailed definitions of all the HTTP Verbs, see RFC2616, RFC5789, and RFC7396.

In the following descriptions, the implementation of an operation that uses a particular verb is assessed as needing to be safe and idempotent:

Safe means that the operation won’t modify the requested resource – or any other resource.
Idempotency means that any single invocation of the operation doesn’t generate side-effects that cause subsequent invocations to return a different result. This doesn’t mean that successive invocations must return the same result – details of the credit card account that you retrieved yesterday may have changed in the meantime, for example – it only means that the invocation itself doesn’t cause the results to be different.
 
GET
GET indicates a request to retrieve one or more resources. The request URI and query parameters identify the resource(s) that the server should return. If the server deems the request valid (meaning authenticated, authorized, acceptable), it responds with a representation of the resources in either XML or JSON, depending on the requested content-type.

Within U.S. Bank, GET requests are used to retrieve information about any type of addressable resource. The two most important use-cases are:

Retrieve a specific resource instance. The instance is (usually) identified by ID in the request URI. We allow the usage of query parameters. However, depending on the sensitivity of the data, we might decide to use POST instead and send the necessary data in the body.
Retrieve an array of instances of the same resource. The resource is identified by name in the request URI. The set of instances that are returned is (typically) filtered through the use of query parameters. For example, here we ask for only those credit card transactions that were initiated by a particular merchant.
We don't have a restriction on how many query parameters are allowed. However, if you start to see too many query parameters in the URI, maybe its time to re-thing the functionality of the API. It might be doing too much.
Example: GET /bank-accounts/accounts/12345/transactions?accountHolderName=Joe

HTTP status code

A successful GET request returns one of the following status codes:

200: The requested information was successfully retrieved and can be found in the response body. Also used when a GET is issued for a collection and no matching items are returned in the response array.
203: The information that was retrieved is incomplete. We don't see this too often. 
204: The request was successful; the response doesn’t contain a body. You will see this when the request kicks off some asynchronous process and the response cannot be sent back immediately.
304: This is used if the If-Modified-Since header was included in the request. The 304 code means that the requested resource hasn’t been modified since the date given in the header, and so it isn’t returned in the body.
Safety and idem-potency

The implementation of a GET method must be safe.
The implementation of a GET method must be idempotent.
 
POST
The U.S. Bank Enterprise API Program recognizes three uses of POST:

To create a new resource instance: The request URI identifies the resource where the new instance needs to be created at. The new instance is populated with the data that’s provided in the message body. This is the most common use of POST. 
After the successful creation of the resource, a 'Location' Header needs to be sent back in the response.
To validate data: A POST request can be used to evaluate the information that’s provided in the message body, and return an indication of whether or not the data is valid. How the indication is returned (HTTP status code, header, or message body) is defined by the operation itself.
To execute some action: Usually this is something like revoking access to an existing resource. 
As a “secure GET”. There are cases where a resource-retrieval operation (normally a GET) defines query parameters that contain sensitive data. However, the request URI that’s transmitted these parameters is, by nature, insecure. In these cases, the query parameters can be transmitted in the body of a POST method, and thus ensure security. (Note that a GET request doesn’t allow a body.)
HTTP status code

A successful POST request returns one of the following status codes:

200: Used for validation, “secure GET”s, and partial updates.
201: Used for synchronous resource creation. The URI of the new resource must be returned in the Location header.
202: Used for asynchronous resource creation. The request was successfully received and validated by the server , but the requested resource hasn’t yet been created.
Safety and idempotency

The implementation of a POST method that creates a resource…

…cannot be safe.
…cannot be idempotent.
The implementation of a POST method that modifies a resource…

…cannot be safe.
…must be idempotent.
The implementation of all other types of POST methods…

…must be safe.
…must be idempotent.
 
PUT
The U.S. Bank Enterprise API Program identifies two use cases for a PUT request.

To replace the resource identified by the request URI.
To create a resource, where the ID of the new resource is known and specified by the client in the request URI.
HTTP status code

The most common success status codes within U.S. Bank for PUT requests are:

200: In cases where an existing resource has been replaced.
201: For cases where a resource has been created.
202: For cases when the request is successful, but the subsequent resource has not yet been created. This indicates that the server has accepted the request, and for the client to check back later to see if it has been created.
Safety and idem-potency

The implementation of a PUT method cannot be safe.
The implementation of a PUT method must be idempotent.
 
PATCH
PATCH may be used to partially update a resource instance. As mentioned earlier, we don't see too many teams using Patch.

If an API supports PATCH, please consult with the EASE Governance team.
The extension of the standards to support PATCH is intended to allow more flexibility in building transformational REST services. Prior to the adoption of PATCH in our standards, partial updates were implemented with a POST operation. Either method is acceptable for partial updates now.
HTTP status code

The most common success status codes within U.S. Bank for PATCH requests are:

200: For successful partial updates.
202: For cases when the request is successful, but the subsequent resource has not yet been updated. This indicates that the server has accepted the request, and for the client to check back later to see if it has been updated.
204: The update was successful; the response doesn’t contain a body.
Safety and idem-potency

The implementation of a PATCH method cannot be safe.
The implementation of a PATCH method cannot be idempotent.
 
DELETE
A DELETE request deletes the resource identified by the URI.

Some resources support a so-called “soft delete”, in which the resource is not completely removed, but instead is put into a state of restricted access or capability. For example, an account may be deactivated or a reservation may be cancelled, even though the underlying resources may still reside on the server for audit purposes. In such cases, it is best to consider the use case from the client’s perspective. If the client can no longer access the resource, such that a corresponding GET would return a 404, then this is a deletion, and modeling a DELETE is appropriate. If a client can access the resource, and perhaps even re-instate the resource, then this is not a deletion, so model a PUT/PATCH instead, which the client can use to alter a status parameter through a set of enumerated states.

HTTP status code

The most common success status codes within U.S. Bank for DELETE requests are:

200: In cases where a response body is needed (which should be rare). Note that once a resource has been deleted, a subsequent call to the same DELETE endpoint should result in a 404 Not Found error, not a 2xx, since the request to delete the resource cannot be fulfilled.
204: If the response doesn’t have a body (much more common).
Safety and idem-potency

The implementation of a DELETE method cannot be safe.
The implementation of a DELETE method must be idempotent.

All HTTP Methods may product a payload in the response body (GET, POST, PATCH, PUT, DELETE)
Only the following HTTP Methods may include a payload in the request body (POST, PATCH, PUT)
 

HTTP status codes
The HTTP specification defines a wide variety of acceptable status codes. However, the U.S. Bank Enterprise API Program only recognizes a subset. The following sections give the acceptable codes.

2xx status codes
The 2xx status codes indicate that the client’s request was successfully accepted, understood, and processed.

* 200 OK
Used as a catch-all response for successful operations. 200 is used for a success response to most GET requests. It is also used as the correct response for successful updates, or creates where a new resource does not have an accompanying URI.

* 201 Created
Always used in conjunction with a successful POST or PUT that created a new resource. A 201 must be accompanied by a Location header that gives the URI address of the newly created resource.

* 202 Accepted
The request has been accepted for processing, but the processing has not been completed. The entity returned with this response should include an indication of the request’s current status and either a pointer to a status monitor or some estimate of when the user can expect the request to be fulfilled.

* 203 Non-Authoritative Information
In the U.S. Bank API, 203 is used to indicate “partial success”. More accurately, it means that the response is incomplete. The two most common scenarios are:

The definition of a resource is spread across multiple servers, and one of these servers is down.
The complete list of resources that’s supposed to be returned is compiled from multiple servers, and one of these servers is down.
This use of 203 is strongly discouraged. If a server is down, an API should return 500.

* 204 No Content
The server has fulfilled the request but does not need to return an entity-body, and might want to return updated header information. The 204 response must not include a message-body.

* 207 Multi-Status
“A Multi-Status response conveys information about multiple resources in situations where multiple status codes might be appropriate.” (http://restpatterns.org/HTTP_Status_Codes/207_-_Multi-Status)

 
3xx status codes
The 3xx class of status codes would be used to redirect the CLIENT to where the resource is available. The CLIENT will need to take additional action to access the resource.

* 301 Moved Permanently
The requested resource has been assigned a new permanent URI and any future references to this resource SHOULD use one of the returned URIs. Clients with link editing capabilities ought to automatically re-link references to the Request-URI to one or more of the new references returned by the server, where possible. This response is cacheable unless indicated otherwise.

The new permanent URI SHOULD be given by the Location field in the response. Unless the request method was HEAD, the entity of the response SHOULD contain a short hypertext note with a hyperlink to the new URI(s).

If the 301 status code is received in response to a request other than GET or HEAD, the user agent MUST NOT automatically redirect the request unless it can be confirmed by the user, since this might change the conditions under which the request was issued.

* 302 Found
The requested resource resides temporarily under a different URI. Since the redirection might be altered on occasion, the client should continue to use the Request-URI for future requests. This response is only cache-able if indicated by a Cache-Control or Expires header field. The temporary URI should be given by the Location field in the response.

* 304 Not Modified
The 304 response is used in cases of a GET request, where details from a previous request (cache information) are sent via request headers. If the requested resource has not been modified according since the previous request, the server may send back a 304 response.

Note: When automatically redirecting a POST request after receiving a 301 status code, some existing HTTP/1.0 user agents will erroneously change it into a GET request. Refer to http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html for further details on 3xx status codes.

 
4xx status codes
The 4xx status codes represent client-side errors.

* 400 Bad Request
There was a syntax violation in the request. The most common instances are: * A required element (property or parameter) is missing. * The wrong type of data was passed as the value of an element.

* 401 Unauthorized
This response is given when a client request either lacks user authentication information, or the authenticated user does not have access to the requested resource. 401 errors are generated by the gateway, only, and need not be added to individual API descriptions.

* 403 Forbidden
The server understood the request, but is refusing to fulfill it. Authorization will not help and the request SHOULD NOT be repeated. If the request method was not HEAD and the server wishes to make public why the request has not been fulfilled, it SHOULD describe the reason for the refusal in the entity. If the server does not wish to make this information available to the client, the status code 404 (Not Found) can be used instead. The 403 errors are generated by the gateway and the back-end systems, and need not be added to individual API descriptions.

* 404 Not found
Used when a parameter in the request URI cannot be mapped to a resource. There are two additional uses for a 404: * If the API defines a particular query parameter as a “faux path parameter”, and that query parameter value is missing or invalid, the API should throw a 404. * If the API defines a profileReferenceId as a custom header and the profileReferenceId header value is missing or invalid, the API should throw a 404.

* 405 Method Not Allowed
This response is sent when a client attempts to make a request with an HTTP verb that is not allowed for the resource specified by the request URI.

* 406 Not Acceptable
The requested media type cannot be served. For example, if a client calls an API with Accept header set to application/pdf, the server may respond with a 406 as the service supports only application/json and application/xml media types.

* 409 Conflict
The request violates a business rule. For example, let’s say a “widget” object can only be deleted if its status is “inactive”. If the caller attempts to delete an active widget, the API should return a 409 error.

* 415 Unsupported Media Type
This response is sent in cases where the client sends in a message body in a format that is not supported by the server. For example, if the server only accepts messages with a content type of application/xml and a client sends in a message with a content type of application/json, a 415 may be returned.

* 429 Too Many Requests
The API management/proxy layer issues this response when the requesting client has exceeded specified rate limits. Rate limits are specified at the management layer, and may differ based on requesting client, resource, HTTP verb, time of day, or other variable.

Note: Refer to http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html for further details on 4xx status codes.

 
5xx status codes
The 5xx class of status codes are return when the server is unable to service the request (examples:timeouts, etc) or an unexpected error has occurred on the server (examples: server exception, database error, etc). The client can repeat the request at a later time.

* 500 Internal Server Error
This error is returned when something has gone wrong on the server-side. It is not necessary to indicate the exact point of failure in the response to the client.

* 503 Service Unavailable
The server is currently unable to handle the request due to a temporary overloading or maintenance of the server. The implication is that this is a temporary condition which will be alleviated after some delay. If known, the length of the delay MAY be indicated in a Retry-After header. If no Retry-After is given, the client SHOULD handle the response as it would for a 500 response.

Note: Refer to http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html for further details on 5xx status codes.

 
HTTP message bodies
Message bodies are the actual content of requests and responses. These bodies are usually transferred in either XML or JSON, although any content type is technically allowed as long as the server accepts it (e.g. PDF, HTML or plain text). The way that messages are sent and received over HTTP is called content negotiation.

JSON should be the default format and XML should only be used in special cases. If you need an exception, please reach out to EASE Governance team.

The fields should be named in a camelCaseWithLeadingLowercase format. If you need an exception, please reach out to EASE Governance team.

The fields should be spelled out completely unless its a well known industry term.

Sample JSON payload
{
    "data": [{
        "client": {
            "userName": "johny_west",
            "email": "john.west@usbank.com",
            "name": "John G. West",
            "phoneNumber": "+1 991 122 3433",
            "address": {
                "lineOne": "8879 West St",
                "lineTwo": "Suite 2000",
                "city": "Atlanta",
                "postalCode": "30122",
                "region": "GA",
                "country": "US"
            },
            "gender": "male"
        }
    }]
}
 

The EASE Governance team and the API Product team  have collaborated and come up with a standard error payload that can be used by both internal and external consumers for both internal and external APIs.

 

Versioning
API Versioning is required when changes are made to existing APIs that will break clients who are already using them. At the highest level, API changes can be categorized into two different buckets: Those that would break an existing client implementation, and those that would not. 

Backwards-compatible (non-breaking) changes (Minor Versions):
Adding a method to an API interface
Adding an HTTP binding to a method (Note: The only binding specified for APIs should be ‘https’ unless special approval has been requested and granted from EASE Governance team.)
Adding an optional field to a request message
Adding a field to a response message
Adding a value to an enum
Backwards-incompatible (breaking) changes (Major Versions):
Removing or renaming a service, required request field, method or enum value
Changing an HTTP binding (Note: Only https binding should be used)
Changing the format or type of an existing request or response field
Changing any part of the URL path of the API
Please follow these standards for versioning APIs:

Whenever possible, attempt to avoid the creation of new major versions. It will result in increased support efforts for your development team (patching and supporting multiple versions of the same API), and will often result in customer push-back due to the time and cost they will incur to migrate their applications to the latest version of the API
Any time a breaking change is required, leave the existing API URI in place, functional, and create a new API URI with the new major version number. Both APIs must exist simultaneously for a period of time to allow clients time to migrate to the latest versions (see “Deprecation” section for additional information)
Major version numbers should be whole numbers only – no decimals or “major_minor”
Major version numbers should appear after the base-path and before the api name, such as:
{Basepath}/v1/{api-name}/{resource-path}
The Base Path should be short and it should contains one or two levels not more than that.
For Example :
https://api.usbank.com/core/v1/customers/accounts
https://api.usbank.com/loans/auto/v1/customers/accounts
Minor version numbers are not included in the URI or specified by the client.
Previous minor versions deployed to application servers can simply be overwritten with the latest minor version of the API.
Ensure all documentation (API Documentation and Developer Guides, etc) are updated to reflect both major and minor revisions.

 

API Deprecation
As new major versions are created, previous major versions must be retained and supported for a finite amount of time to allow consumers of the previous versions time to migrate to the most recent version.

General recommendation is to have no more than two live versions of your API available at any one time and to have a transition period of no more than 6 months before the full depreciation of the old version of the API. Give developers at least one cycle to react before obsoleting a version.

When a new major API version is created and deployed to production, all older revisions should be considered “deprecated” and the following should take place:

Documentation updated (API docs, Developer Guides, Operation Support Guides)
Security updates and defect fixes must be continuously applied to all versions of the API in production
Clients notified
No new access permissions should be granted to previous versions of the API – All new requests for API access should be granted only on the latest major version of the API
API Version Lifecycle Phases are as below:
Active: The most recent version of the API that accepts client requests. New user can subscribe to, and access, the active version. Existing users can subscribe to, and access, the active version.–When a new minor version is released , all existing users subscribed to v2.0 are automatically subscribed to v2.1.
Deprecated: Deprecated versions are major versions prior to the active version (e.g. v1.X is Deprecated, v2.0 is active). New users CANNOT subscribe to, or access, a deprecated version. Existing users who have access to the deprecated version can continue send requests within existing applications and subscribe the API for new applications. Existing users will be supported for bug fixes as well as production & integration support. No updates except essential patches (security, compliance, bug fixes) can be applied to a deprecated version. Deprecated version will be available for 6 months. Deprecated version may be removed due to critical security.
Sunset: New users CANNOT subscribe to, or access, a sunset version. Existing users who have access to the sunset version can continue to send requests within existing applications, but can no longer subscribe the API for any new applications. Existing users will NOT be supported for bug fixes. Existing users will be supported with ONLY production & integration support. Sunset version will be available for 6 months beyond deprecated state.
Unsupported: New users CANNOT subscribe to, or access, an Unsupported version. Existing users who have access to the Unsupported version can continue to send requests within existing applications, but can no longer subscribe the API for any new applications. US Bank will be NOT be providing any support to the API. Unsupported version will be available for 12 months beyond sunset.
Retired: When a major version is retired, no user can subscribe to, or access, the version.–The endpoints will be deleted and customers will get a 404 error–US Bank will be NOT be providing any support to the API.–A major version can be retired when one of the following sets of criteria is satisfied:1.Two years after a deprecated version has been available in production for at least the minimum contractually-agreed-upon period of time.
When existing clients who consume an older version of your API request enhancements to the API, this can be used as leverage to get them to migrate to the latest version.

Maintain a release notes for the API's across different versions, this helps the consumer to know the changes that happened between versions. This also enables developers to quickly locate the changes and update their code base to integrate with the new API.

 

HTTP Message
The Hypertext Transfer Protocol defines a set of rules and formats for transporting data between machines. It does this using a request/response pattern. In the context of the U.S. Bank Enterprise API Program the pattern follows this trajectory:

An application that’s running on an end-user’s PC or mobile device (the client) sends a request message to a server that’s running inside of U.S. Bank.
The request message asks the server to find a set of resources (the equivalent, more or less, of objects in Java or records in SQL), or create or modify a resource, or perform some function such as sending an email message.
The server finds a service that can fulfill the request.
The service does whatever it’s been asked to do and reports back to the server.
The server forms a response message that tells you whether or not the request was successfully fulfilled and that contains the requested information, if applicable, and then sends this response message back to the client.
The simplified examples, below, show you what the client’s request message and server’s response message look like when they’re expressed in HTTP.

HTTP Request/Response Example 1: Retrieve Information
Let’s say you use a U.S. Bank app on your phone to retrieve information about a specific account transaction. The HTTP request message that the app creates to represent such a request would look something like this:

GET /bank-accounts/accounts/12345/transactions/100456 HTTP/1.1
Host: api.usbank.com
Accept: application/json

The HTTP response message that the server creates and sends back to the client after it (or a related service) has successfully performed the request looks like this:

HTTP/1.1 200 OK
Date: Mon, 23 March 2014 22:38:34 GMT
Content-Type: application/json
Content-Length: 94
{
    "transactionId": "10045",
    "amount": "100.00",
    "accountHolderName": "Joe",
    "date": "2018-01-01"
}
GET /bank-accounts/accounts/12345/transactions/100456 HTTP/1.1
The first line of the HTTP request is called the request-line comprises three parts:
GET: This is the request verb. It tells the server what sort of operation to perform (GET means “retrieve information”).
/bank-accounts/accounts/12345/transactions/100456: This is the request URI; it identifies the resource that you’re interested in. Here, the URI identifies transaction #100456 within credit card account #12345.
HTTP/1.1: This is the version of the HTTP protocol that this message uses. Currently the protocol is always HTTP/1.1.
HTTP Request: Headers
The other two lines in the request are HTTP headers:
Host: api.usbank.com
Accept: application/json
Headers act as metadata for the request. The two headers in the example specify the domain that’s expected to handle the request (the Host header), and the data format that the caller wants the server to use when it forms its response (Accept).

HTTP Response: Status-line

The first line in the HTTP response is the status-line:
HTTP/1.1 200 OK
The status-line identifies the HTTP protocol (again, it’s always HTTP/1.1), and, more important, it gives a general assessment of the success or failure of the operation. The 200 OK status shown here means the operation was successful.
HTTP Response: Headers
Next, we see some response headers that supply metadata about the response:
Date: Mon, 23 January 2018 22:38:34 GMT
Content-Type: application/json
Content-Length: 94
Date is the moment-in-time that the response was sent back to the client.
Content-Type is the format of the data that’s returned in the response body.
Content-Length is the size of the data, in bytes.
Note: The blank line that follows the headers is important: It separates the header section from the message body that follows.
HTTP Response: Body
After the header section, we see the response body (sometimes called the payload), which carries the information that we requested:

{
    "transactionId": "100456",
    "amount": "100.00",
    "accountHolderName": "Joe",
    "date": "2018-01-01"
}

As requested, the data is returned to the client as a JSON object.
 

HTTP Request/Response Example 2: Create a Resource Instance
HTTP messages can also be used to create a new instance of a resource. This example shows the request and response messages that create a new credit card transaction for account #12345.

HTTP Request

POST /bank-accounts/accounts/12345/transactions HTTP/1.1

Host: api.usbank.com

Content-Type: application/json

Accept: application/json
{
    "amount": "200.00",
    "accountHolderName": "Joe",
    "date": "2018-01-01"
}

Note the differences between this message and the message in the previous example:

The HTTP verb is POST, which indicates that the caller wants to create an instance of a resource (note that POST doesn’t always mean create; we’ll talk about what POST really signifies later).
The request URI points to a resource collection, transactions, rather than a resource instance. The transactions collection acts as template for the resource instance that will be created, and then also acts as a container that stores the instance.
The Content-Type header has been added; it describes the format of the data that will appear in the request message body.
The message contains a message body (following the header block) that describes the new transaction.

HTTP response

HTTP/1.1 201 Created

Host: api.usbank.com

Location: /bank-accounts/accounts/12345/transactions/100529

The 201 status means that the new instance was successfully created.
The Location header gives the URI of the newly-created instance. You could pass the value as the request URI in a subsequent GET operation to retrieve the new instance.
 
Paging

Paging allows you to limit the number of rows returned in a single API response, speeding up API processing time, limiting network transport delays, and making the results more digestible to the client application and user.

Please follow these standards for paging in APIs:

All APIs that can return multiple results should have paging capability.
Paging specification fields should be optional for the requestor and should have a pre-set default value determined by the US Bank API development team. The pre-set default value should be determined based on processing time and user-experience, but often “20” is a good default value to use as a starting point.
Paging request fields should be accepted in the query string and should include the following.
pageNumber: Which page to return
pageSize: The number of records to return in a given page
The response should return
a total count of all the records available.
The size of this page.
total number of pages.
The previous page number.
The next page number.
When limits and offsets are provided, a links section within the payload should contain links for the first, self, next and previous pages of data within the API response.
Sample paginated response:

{
    "totalEntries": 16,
    "pageSize": 1,
    "hasPreviousPage": true,
    "hasNextPage": true,
    "currentPage": 1,
    "totalPages": 10,
    "links": {
        "first": "http://example.com/articles",
        "self": "http://example.com/articles?pageNumber=1",
        "next": "http://example.com/articles?pageNumber=2",
        "last": "http://example.com/articles?pageNumber=10"
    },
    "data": [{
        "client": {
            "username": "johny_west",
            "email": "john.west@usbank.com",
            "name": "John G. West",
            "phoneNumber": "+1 991 122 3433",
            "address": {
                "lineOne": "8879 West St",
                "lineTwo": "Suite 2000",
                "city": "Atlanta",
                "postalCode": "30122",
                "region": "GA",
                "country": "US"
            },
            "gender": "male"
        }
    }]
}
The body of the HTTP response of an API that offers pagination will usually contain two top-level properties that echo the names and values of the pagination query parameters. Details…

For operations that provide “search criteria” query parameters – parameters that filter the set of objects that are returned – the filter is applied before the pagination.
When you’re paging through a data set, it’s important that you maintain a stable set of search criteria values across successive invocations.
Between each paged call, the set of objects that are stored in the data source may change. Thus, there’s no guarantee that the accumulation of multiple pages, retrieved through successive invocations, will produce a complete set of the objects in the data source.
Obviously, if the paging parameters are changed on the client side, the pagination results start over from the beginning.
 

 
Sorting
Sorting allows the client application to change the sort order when multiple objects are returned by the API.

Please follow these standards for sorting in APIs:

Sorting is specified in the query string using the “sortBy” variable.
Sorting direction is specified in the query string using the “sortOrder” variable with values of something like 'ascending' or 'descending.
Sorting can be specified on multiple fields, in order, just like in a database query using “ORDER BY”
 
Filtering
Filtering refers to limiting the data sets, just like a “WHERE” clause in a database query.

Please follow these standards for Filtering in APIs:

Filtering is specified in the query string using individual fields for each filter
Filtering can be specified on multiple fields Example: “/atms?zip=90210&radius=5” would return a list of ATMs that are within a 5 mile radius of the zip code 90210
 
Field Limitation
Wherever possible, especially with large response payloads, response fields should be allowed to be specified by the client application.

Please follow these standards for API Field Limitation

Provide this feature when response payloads are large (over 1k) and contain many fields (more than ten)
Field limitation is specified in the query string using the “fields” parameter
Multiple fields can be specified in a comma-separated list Example: “/customers?fields=firstName,lastName,eMail” would return a list of all customers first names, last names, and e-mails, omitting the many other details available as part of the standard customer response API (which may include their physical address, phone number, social security number, date of birth, account list, etc).
 
API Security
API Security is a critical area of managing an API ecosystem. A key function of API management provides the enforcement of authorized access and usage of published APIs. The areas of concern relating to securing APIs are as follows:

API Access Controls: Authentication, Authorization and Session Management
OAuth 2.0
API Auth (Verify API Key)
JWT JSON Web Token auth
Encrypted Service Transport and Message level Security
One way TLS protocol for HTTPS
Two way TLS protocol for HTTPS
API Secure Design Concerns
JSON & XML Threat Protection
Injection Protection using RegEx
API Governance: Audit, Monitor, Gateway Management
Spike Arrest
Quota
Concurrent Rate Limit
 
API Access Controls: Authentication, Authorization, & Session management
API Key Auth

Access Controls for API Usage Frequency: API Keys

Require API keys for every request to the protected endpoint even PUBLIC endpoints (i.e. ATM Locator).
Return 429 "Too Many Requests" HTTP response code if requests are coming in too quickly.
Revoke the API key if the client violates the usage agreement.
Do not rely exclusively on API keys to protect sensitive, critical or high-value resources. API Keys should be utilized in conjunction with another form of API authentication.
However, if an Application has a very specific need for credentials that are not stored internal to the US Bank Identity Stores, the credentials may be stored in the Apigee (API Gateway) Key Value Map as this is an approved encrypted storage.
Identity based Authentication

API’s that require User Authentication using credentials of a Customer or an Employee/Contractor, the authentication will be delegated by the API Gateway to a centralized Identity Provider. US Bank on premise Ping Federate acts as an Identity Provider. Through Identity Provider integration Ping Federate provides the following Identity Stores:

Ping Directory: for external accounts such as US Bank Customers and Partners
Active Directory: for internal employees and contractors of US Bank and affiliates
The API Gateway (Apigee) will leverage PingFed as an Identity Provider to perform authentication verification for a given set of credentials. Apigee leverages OpenID Connect HTTP flow as the protocol to PingFed. Upon successful authentication PingFed returns an Auth Code to Apigee. Apigee verifies a JWT based ID Token and the invoked endpoint to retrieve additional attributes of the logged in consumer. Apigee generates the access token based on the original client id on behalf of the logged in consumer and sends the Access Token to the customer. The customer leverages the Access Token to access APIs that are privileged for the customer

Authorization

Authorize using OAuth. This protocol allows for apps to gain limited access to a user’s protected resources without the need for the user to divulge their login credentials to the application client.

The API Gateway (Apigee Edge) include an authorization server implementation and can generate and validate access tokens. OAuth will be the primary solution for providing authorization from client to APIs and APIs to Back End services following an “implicit” or “resource owner password credentials” flow whereby credentials only have to be presented one time and thereafter an access token is utilized.

Authentication & Authorization using JWT

Access Control Decisions: JWT as the format for securing tokens, can be used for stateless authentication, authorization, and session management in the form of ‘user claims’ Access Control Authorization:

Utilizing a JWT for Authorization through an auth header as a Bearer Token across domains. Use Cases
Protection for back end endpoint access; endpoint would reject communication w/o a valid JWT. TOS team would do 1-way TLS vs Mutual Auth. JWT protection on the Tier 3 network would be an alternative to 2 way SSL.
Edge create a JWT (along with other identifiers) to pass along to the back end for verification. (Validate Enrich Transform Route Operate)
Authentication & Authorization using JWT Access Control Decisions: JWT as the format for securing tokens, can be used for stateless authentication, authorization, and session management in the form of ‘user claims’ Access Control Authorization:

Utilizing a JWT for Authorization through an auth header as a Bearer Token across domains. Use Cases
Protection for back end endpoint access; endpoint would reject communication w/o a valid JWT. TOS team would do 1-way TLS vs Mutual Auth. JWT protection on the Tier 3 network would be an alternative to 2 way SSL.
Edge create a JWT (along with other identifiers) to pass along to the back end for verification. (Validate Enrich Transform Route Operate)
API Secure Transport
In order to enforce the integrity of transmitted data, the transport protocol for APIs will enforce TLS 1.2. For highly privileged API exchanges (example: money movement, account transactions, etc) the use of mutually authenticated client-side certificates using US Bank PKI issue certs will be required. The API Gateway will support registration of a client and/or server certificate.

Payload Message-Body encryption
Employ message level security, when sending data off premise is must be an encrypted message (along with transport TLS encryption). Message level encryption should be at least AES-128 following a Public Private Key (RSA method).

Restrict HTTP methods
Apply a whitelist of permitted HTTP Methods e.g. GET, POST, PUT. Reject all requests not matching the whitelist with HTTP response code 405 Method not allowed. Make sure the caller is authorized to use the incoming HTTP method on the resource collection, action, and record.

Input Validation
Validate input: length / range / format and type. Achieve an implicit input validation by using strong types like numbers, Booleans, dates, times or fixed data ranges in API parameters Constrain string inputs with regular expressions. Reject unexpected/illegal content by making use of validation/sanitation libraries or frameworks in your specific language. Define an appropriate request size limit and reject requests exceeding the limit with HTTP response status 413 Request Entity Too Large

Cross Origin Resource Sharing
Cross-Origin Resource Sharing (CORS) is a W3C standard to flexibly specify what cross-domain requests are permitted. By delivering appropriate CORS Headers your REST API signals to the browser which domains, AKA origins, are allowed to make JavaScript calls to the REST service. Disable CORS headers if cross-domain calls are not supported. Be as specific as possible and as general as necessary when setting the origins of cross-domain calls Apigee Ref: https://docs.apigee.com/api-platform/develop/adding-cors-support-api-proxy

Sensitive Info in HTTP Requests
REST APIs need to be careful to prevent leaking credentials. Passwords, security tokens, and API keys should not appear in the URL:

This is OK:

https://example.com/resourceCollection/(id)/action
https://twitter.com/vanderaj/lists
NOT OK:

https://example.com/controller/(id)/action?apiKey=a53f435643de32 (because API Key is seen in the URL)
XSS (Cross Site Scripting)
XML Threat Detection: https://docs.apigee.com/api-platform/reference/policies/xml-threat-protection-policy

Use RegEx to protect against SQL Injection and other Intrusion Attacks
Injection based attack vectors are the most popular approaches in malicious API consumers. The primary protection is to set policies in an API Gateway that will evaluate content against predefined regular expressions. If any evaluate to true, the message is considered a threat and is rejected. Protecting against SQL Injection per Apigee: https://docs.apigee.com/api-platform/security/content-based-security Use regular expression protection patterns: https://docs.apigee.com/api-platform/reference/policies/regular-expression-protection The following regular expression defined as a “pattern” in Apigee Edge will detect SQL injection attacks using the forbidden SQL: delete, exec, insert, shutdown, update

 RegEx
<Pattern>[\s]*(?i)((delete)|(exec)|(drop\s*table)|(insert)|(shutdown)|(update)|(\bor\b))</Pattern>
Security Governance
Audit logs

Basic logging and monitoring for low risk apps is built into the API Gateway solution. Medium to High risk APIs may need to generate additional log data either in the API Gateway logs or in the app logs. Ultimately, this log data must end up in the ISS SIEM. Logs and audits should be redacted so that any payload being logged to troubleshoot an issue does not contain confidential, sensitive data nor should they contain PCI data.

 

Gateway System & Traffic Monitoring

API Threats - For cloud based APIs, Apigee Sense monitors for BOTs and other dynamic threats.

Service Level Agreements – ensure APIs are registered in the API Gateway (Apigee) with configurations to arrest volume spikes even if an SLA has yet to be defined. The API Gateway supplies API utilization data either globally or by API consumer.

Gateway System Vulnerability Governance

As a form of Threat Prevention, the API Gateway components will be required to undergo Scan code, Scan systems (API Gateway components)

Fortify code scans occur during the CI/CD Pipeline process.

ISS Threat & Vulnerability scan on premise Apigee components periodically. Apigee policy code is XML. Apigee callout policies can be Java, Javascript, other. All of this code in scope for code scan.

API Gateway in cloud is scanned by Apigee as the vendor.

Key management

All keys must be issued by API Support team.

Certificate expiration notices will be sent to one or more contacts at least 60 days prior to expiration. Implementation of new keys will be managed by authorized Sysadmins.

Entrust PKI certificates will be managed by the ISS Key Mgmt Team

Encryption in the KVM (Apigee) will be managed by Apigee?

Access governance tools

API Gateway Role Based Access Control (RBAC) for both the gateway itself and the Developer Portal is defined and managed by Sysadmins on the gateway & portal native security.

Policy managed within Apigee for Customer Developer Portal users (if this can be mapped to an LDAP enforcement this would be ideal)
PingFed would only handle Authentication
NOTE: User Access to the API Gateway by US Bank developers will require a corporate id (i.e. preferred ID) via Ping Federate SSO. Access must be granted via the internal access provisioning system.

Cosmos / Access Management is the system of record (SOR) for employee & contractor access to the API Gateway solution. Access requests, approvals and certification is performed via this system. The API Gateway and Developer Portal access provisioning manual handoff to Sysadmins must be reconciled at least every 30 days. This ensures that the Access SOR and API Gateway user lists are in sync. (Built into solution)

APIs will be evaluated by the appropriate Risk Management teams. At a minimum, evaluation criteria should include:

Exposing Customer PII and PCI data. Refer to USB Data Protection & Privacy Appendix V: Information Classification
High Risk transaction capability Developer/Designer Questionnaire for Securing API
Developers Guide
Steps to create/modify APIs
 

API Development
All existing APIs will be subject to a gate review by the API product team to determine if the APIs meet the prescribed best practices. Metrics gathered will be used on an ongoing basis to continually improve the quality of the APIs. If major changes are required to make the existing app work with Apigee a code rewrite might be warranted.

All new API development will leverage an easy to use API framework that will significantly accelerate developer time to value.

Make a decision on using eAPI framework[FAR1] .
E2E testing with service virtualization and test data generation
ATDD
Begin API Development
Performance Testing
API Testing
Unit Testing:

All methods should preferably be unit tested.
Limit the use of mocks so that code is more modular.
Use asserts to verify results.
A suitable tool like SonarQube will be used to collect code quality metrics.
Continually improve the metrics around code coverage and cognitive complexity to avoid any accidental complexity:
Minimum of 50% coverage is required for existing private APIs
Minimum of 80% coverage is required for new public, private and partner APIs
Coverage should not drop in subsequent releases of the API on metrics gathered by SonarQube.
API Testing:

Functional
Does the API work/function as expected?
Were any changes made that would unintentionally break existing consumers of the API?
Performance
How well does the API perform?
If the API is existing, does it meet the previous SLA?
If the API is new, what will the SLA be defined as? You must base this on performance testing
Security
Does it pass API Security Testing?
Static Code Analysis to detect security vulnerabilities like cross-site scripting, SQL injection, etc.
API Testing should be as automated and scripted as possible, leveraging third-party on-prem or SaaS offerings to speed the effort up.

API Deployment
A API deployment pipeline playbook will be made available to the developer community once a cohesive strategy is formulated to handle automated CD/CI pipelines. The deployment pipeline will support the following features to make the developer life easier:

A highly available service registry will be maintained and a service instance is responsible for registering itself with the registry. A server side discovery pattern will be implemented to abstract the details of the discovery from the client. A suitable technology like Consul or Apache Zookeeper will serve as the service registry.
The following environments will be supported for CI/CD API deployments:
Non-prod – This will be the dev environment that developers use for development purposes.
Alpha – Equivalent of UAT, environment used to provide early customer previews and solicit feedback. This environment will have an uptime window of 99%.
Prod – Production environment with an uptime window of 99.5%.
API Logging
Service should make use of different log levels when logging. In the lower environment log level can be set to Debug or Trace to capture the payloads or more finer details. In the Prod environment the log level should be set to higher levels like Warn or Error.
Each service should be configured to send logs to centralized logging mechanism like ELK or Splunk.
When logging the payload sensitive information like PII and PCI data needs to be obfuscated to protect the data.
A log aggregation mechanism will be used to analysis the data from different distributed systems used by the API.
To identify the transaction across different layers, it is recommended to add uuid - Universal Unique identifier to the request payload. Value for this field can be combination of multiple fields like CAR_ID ( ID which is assigned by U.S Bank for each application), app name, unique number and any other fields to uniquely identify a transaction. Example 5809-zelle-9879-1231-1231
API Monitoring and Alerting
Service logs needs to be monitored for server errors, timeouts, JVM down, database down or another error messages which affects services availability.
There should be integration with the ticketing system to create severity alerts with right priority to notify the command center or on call team during failure events.
To proactively monitor services, warnings needs to be generated when resource ( CPU, Memory) utilization or number of transaction timeout exceeds a pre-defined threshold
References:
REST API Security Standards – OWASP: https://www.owasp.org/index.php/REST_Security_Cheat_Sheet
OpenAPI Specification: https://swagger.io/specification/
JSON format: https://www.json.org/
JSON API Spec: http://jsonapi.org/