_The main page for Team Red_

## Team
* **Thomas Katz** (Project Manager): thomask156
* **Cole Smith** (Team Leader): Th3OnlyN00b
* **Matthew Clinton** (Secretary): mfclinton
* **Dhruv Khurana** (Client Liaison): khuranadhruv18
* **Andrew Yetts** (Integration Liaison): ayetts
* **Jack Flynn** (Assistant to the Regional Manager): jdflynn

## Research
### Web Server
**NodeJS**: Single-threaded, asynchronous, and I/O operations don't block. Event-driven architecture. Compiled with Google's V8.

**PHP**: Synchronous and I/O blocks. Each server request creates an additional PHP interpreter; uses up lots of RAM. Interpretted at run-time.

**Apache Tomcat**: Deploys Java Servlets.

### Database
**mySQL**: Based on the client server model (client requests a service from the server, server does the meme, connection terminates). Supports data being accessed/stored across storage engines ([storage engines](https://www.sisense.com/blog/beginners-guide-to-mysql-storage-engines/)). Master-slave configurations that allow failover. 

**MongoDB**: Supports regular expression searches. Supports master-slave configurations that allow failover. Runs over multiple servers (same data). Supports concurrent queries, but write blocks.

### Credit Card Processing
1. Get a merchant ID
2. Payment Gateway handles the transaction and communicated with Payment Processor
3. Payment Processor communcates with credit card companies and banks

**Stripe**: Securely make credit card transactions with StripeJS. Charges a flat rate of 2.9% + 30¢. Data portability, meaning they provide assistance for transferring CC information to another processing service if we change our mind. 
