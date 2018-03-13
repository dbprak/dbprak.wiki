[DB Project](Home) / [Worksheet 4 - *"JSON API for Online Shopping"*](WS4) / [Larazon Servlets](Servlets)
# Larazon Servlets

On this page we provide you with a more detailed specification of the servlets that you will develop for the Larazon bookstore.

In general (unless otherwise stated), PRISE expects these servlets to return UTF-8 encoded JSON strings. Therefore, the appropriate MIME type (which can be set in the servlet code using ``response.setContentType(...)``) should be ``"application/json"``.

Some general remarks about JSON:

- JSON arrays are order-dependent, e. g. ``[1,2]`` is not equivalent to ``[2,1]``. Whenever you need to return an array, we will specify the ordering.
- JSON objects are similar to maps or dictionaries. The order of the key/value pairs in the string representation is irrelevant.
- Although we present all JSON examples on this page with proper indentation (“pretty print”), your servlets do not need to contain any whitespaces.

Furthermore, the servlets are only accessed via the HTTP GET operation (plus URL-encoded parameters depending on the particular servlet). For other HTTP requests (POST, PUT, and so on), the behavior is undefined and will therefore not be tested.

<a name="TOC"></a>
## Table of Contents

- [Exercise 1](#Exercise1)
    * [``larazon.search.SearchBooks``](#larazon.search.SearchBooks)
    * [``larazon.search.LoadCover``](#larazon.search.LoadCover)
- [Exercise 2](#Exercise2)
    * [``larazon.shopping.AddToCart``](#larazon.shopping.AddToCart)
    * [``larazon.shopping.ShowCart``](#larazon.shopping.ShowCart)
    * [``larazon.shopping.OrderCart``](#larazon.shopping.OrderCart)
    * [``larazon.shopping.LoadOrder``](#larazon.shopping.LoadOrder)
    * [``larazon.shopping.ClearOrders``](#larazon.shopping.ClearOrders)
- [Exercises 3 & 4](#Exercises3-4)
    * [``larazon.statistics.TrackingFilter``](#larazon.statistics.TrackingFilter)
    * [``larazon.statistics.ShowTrackingData``](#larazon.statistics.ShowTrackingData)
    * [``larazon.statistics.CalcStats``](#larazon.statistics.CalcStats)
    * [``larazon.statistics.ShowStats``](#larazon.statistics.ShowStats)
    * [``larazon.statistics.ClearStats``](#larazon.statistics.ClearStats)

<a name="Exercise1"></a>
## Exercise 1 [⤴](#TOC)

<a name="larazon.search.SearchBooks"></a>
### ``larazon.search.SearchBooks`` [⤴](#TOC)

This servlet implements the search logic for your bookstore by allowing the user to find books that contain certain keywords, either in the ``title`` or ``author`` field. Your search implementation must comply with the following rules:

#### Parameters:

- The keywords for the search are specified as **separate** request parameters **without any values**.
- The search is **case-insensitive**, i. e. it is irrelevant whether the user specifies the keywords in upper or lower case letters (or any combination): The book list retrieved is identical.
- By entering no keywords at all, the user can **browse** the complete list of books in the webshop.
- More keywords narrow the search result, i. e. keywords must be combined in a **conjunctive** manner (**AND**, not OR).

#### Response:

- As for the return type of the servlet, see the following example:

  ```
  [
      {
        "id": 1,
        "title": "Inferno",
        "author": "Dan Brown",
        "price": 17.49,
        "isbn": "978-0385537858",
        "publisher": "Doubleday"
      },
      {
        "id": 2,
        "title": "Cooked: A Natural History of Transformation",
        "author": "Michael Pollan",
        "price": 16.25,
        "isbn": "978-1594204210",
        "publisher": "Penguin Press HC"
      },
      ...
  ]
  ```
  
- The expected output for a search request is an array of book objects, each containing the fields **``"id"``** (number), **``"title"``** (string), **``"author"``** (string), **``"price"``** (number), **``"isbn"``** (string) and **``publisher"``** (string).  The returned books are ordered by their ``"id"``.

#### HTTP errors:

- none (→ Status Code 200)

#### Sample request:

```
/SearchBooks?hello&world
```

In this example your servlet is requested to search for the two keywords “hello” and “world”.

<a name="larazon.search.LoadCover"></a>
### ``larazon.search.LoadCover`` [⤴](#TOC)

This servlet loads a specific book cover from the database and transfers it to the client browser for display. The content type of the HTTP response must be declared as ``"image/jpeg"` so that the browser knows how to interpret the binary data stream in the response body.

#### Parameters:

- **``id``**: Denotes the book ID for which the cover is requested.

#### Response:

- The book’s cover as ``“image/jpeg”``.

#### HTTP errors:

- **``400 (Bad Request)``**: If the ``id`` parameter is not specified, is not a valid integer or refers to a non-existent book, your servlet should return the HTTP status code 400 to the client.

#### Sample request:

```
/LoadCover?id=5
```

<a name="Exercise2"></a>
## Exercise 2 [⤴](#TOC)

Since this is supposed to be an online shop, we have to offer customers basic shopping capabilities. Therefore, you are going to implement three servlets that make up the purchasing process:

- **``AddToCart``** to add a book to your shopping cart.
- **``ShowCart``** to display the current contents of your shopping cart.
- **``OrderCart``** to finally submit an order in the webshop.

<a name="larazon.shopping.AddToCart"></a>
### ``larazon.shopping.AddToCart`` [⤴](#TOC)

This servlet allows the customer to add a book (specified by its ID) to his or her shopping cart.

#### Parameters:

- **``id``**: Refers to the book that the customer wants to add to his or her shopping cart.

#### Response:

- The book that has been added to the shopping cart (as a JSON object). The format is equal to the book format in ``larazon.search.SearchBooks``, e. g.
  
  ```
  {
      "id": 8,
      "title": "The Hit",
      "author": "David Baldacci",
      "price": 16.2,
      "isbn": "978-1455521210",
      "publisher": "Grand Central Publishing"
  }
  ```

#### HTTP errors:

- **``400 (Bad Request)``**: If the ``id`` parameter is not specified, is not a valid integer or refers to a non-existent book, your servlet should return the HTTP status code 400 to the client.

#### Sample request:

```
/AddToCart?id=8
```

<a name="larazon.shopping.ShowCart"></a>
### ``larazon.shopping.ShowCart`` [⤴](#TOC)

With this servlet you can display your current shopping cart, either in the "default" view or in the "detailed" view. In the default view (if the ``details`` parameter is missing or explicitly set to ``false``) we are only interested in the number of books in the shopping cart and their total price.

If ``details`` is set to ``true``, we also want to see the list of all books in the shopping cart.

#### Parameters:

- **``details``**: Boolean value (``true`` or ``false``) to indicate the servlet to return either the default shopping cart view or the detailed view. If this parameter is omitted, the default view is selected.

#### Response:

- A view of your current shopping cart as a JSON object. The default view could look like this:
  
  ```
  {
      "numberOfBooks": 3,
      "totalPrice": 39.20
  }
  ```

- The detailed view adds an array of books (ordered by their IDs) to the above-mentioned JSON object:
  
  ```
  {
      "numberOfBooks": 3,
      "totalPrice": 39.20,
      "books": [
        {
          "id": 8,
          "title": "The Hit",
          "author": "David Baldacci",
          "isbn": "978-1455521210",
          "price": 16.20,
          "quantity": 1
        },
        {
          "id": 9,
          "title": "The 5th Wave",
          "author": "Rick Yancey",
          "isbn": "978-0399162411",
          "price": 11.50,
          "quantity": 2
        }
      ]
  }
  ```

- Note that the book format differs from the book format for previous tasks, in particular the new field **``"quantity"``** (number), which indicates the number of identical books (i. e. books with the same ID) in the shopping cart.

#### HTTP errors:

- **``400 (Bad Request)``**: If the parameter ``details`` is specified, but neither ``true`` nor ``false``.

#### Sample requests:

```
/ShowCart
/ShowCart?details=true
```

#### Hints for implementing the shopping cart:

- You can assume that the book data is entirely static (and will not change over time). This assumption allows you to physically store the books in the session scope (instead of just memorizing book IDs and retrieving the current book data for each ``ShowCart`` request).

<a name="larazon.shopping.OrderCart"></a>
### ``larazon.shopping.OrderCart`` [⤴](#TOC)

A request to this servlet completes the shopping tour and submits an order to the webshop, which contains all books that are in the shopping cart. Since there is no login mechanism, the customer data (such as name, e-mail, address, etc.) must be sent to this servlet as GET parameters.

In contrast to a shopping cart (which does not need to survive a server crash) an order must create a persistent record in the database!

#### Parameters:

- **``firstname``**: the customer’s first name
- **``lastname``**: the customer’s last name
- **``email``**: the customer’s e-mail address
- **``street``**: the customer’s street
- **``zip``**: the customer’s zip code
- **``city``**: the customer’s city
- **``bankCode``**: the customer’s bank code
- **``bankAccount``**: the customer’s bank account

For your convenience, all these parameters do not have to be checked for validity (they can be handled like normal strings). To speed up testing, you can also set missing parameters to some default values (instead of reporting an error to the client, which would make more sense in a real environment).

<a name="larazon.shopping.OrderCart-response"></a>
#### Response:

- A JSON object that serves as an order confirmation, containing all relevant information about the order, as in the following example:
  
  ```
  {
      "sessionId": "d778ef1c-dd9f-4e6c-9e21-7506135f7d8b",
      "timestamp": "2013-06-01 15:12:11.733",
      "customer": {
        "firstname": "John",
        "lastname": "Doe",
        "email": "john@doe.com",
        "street": "myStreet",
        "zip": "myZip",
        "city": "myCity",
        "bankCode": "myBankCode",
        "bankAccount": "myBankAccount"
      },
      "shoppingCart": {
        "numberOfBooks": 3,
        "totalPrice": 39.20,
        "books": [
          {
            "id": 8,
            "title": "The Hit",
            "author": "David Baldacci",
            "isbn": "978-1455521210",
            "price": 16.20,
            "quantity": 1
          },
          {
            "id": 9,
            "title": "The 5th Wave",
            "author": "Rick Yancey",
            "isbn": "978-0399162411",
            "price": 11.50,
            "quantity": 2
          }
        ]
      }
  }
  ```
  
<a name="larazon.shopping.OrderCart-sessionId"></a>

- **``"sessionId"``**: The ``"sessionId"`` field uniquely identifies a session within the bookstore (and thus also an order). However, not every session leads to an order because a customer can cancel the shopping tour without ordering his or her shopping cart. In principle, you are free to generate your own session IDs (provided that they are unique throughout the entire lifetime of this Web application). Alternatively, (even recommended), take a look at the servlet filter ``larazon.session.newSessionFilter``, which takes over the task of assigning session IDs for you. All you have to do is retrieve the session ID by calling ``request.getSession().getAttribute("id")`` in one of your servlets.
    * Note that the field ``"sessionId"`` from the expected output in PRISE is only an **example** and does not have to match your actual output! The same applies to all ``"sessionId"`` values in the following tasks.
- **``"timestamp"``**: Although the order timestamp is only mapped to a JSON string, it must follow the timestamp format of the example (which can be easily achieved by using the [``java.sql.Timestamp.toString()``](https://docs.oracle.com/javase/1.5.0/docs/api/java/sql/Timestamp.html#toString()) method).
    * Similar note as for the ``sessionId``: The timestamp values from the PRISE feedback are only **examples** for demonstrating the correct timestamp format.
- **``"customer"``**: The ``"customer"`` object consists of the customer information specified by the request parameters.
- **``"shoppingCart"``**: The ``"shoppingCart"`` object has the same format as the detailed view of the [``larazon.shopping.ShowCart``](#larazon.shopping.ShowCart) servlet.

#### HTTP errors:

- **``400 (Bad Request)``**: If the shopping cart is empty.

#### Sample requests:

```
/OrderCart?firstname=John&lastname=Doe&email=myEmail&street=myStreet&zip=myZip&city=myCity&bankCode=myBankCode&bankAccount=myBankAccount
/OrderCart     (if default values are defined)
```

#### Important notice:

- After you call the ``OrderCart`` servlet, you must make sure that the HTTP session is closed properly (which can be done by calling ``request.getSession().invalidate()``). Otherwise, the ``NewSessionFilter`` would not assign a fresh new session ID after the purchase, which ultimately violates our own rule of unique session IDs.

<a name="larazon.shopping.LoadOrder"></a>
### ``larazon.shopping.LoadOrder`` [⤴](#TOC)

The purpose of this servlet is to retrieve completed orders. It takes the session ID that corresponds to a particular order and returns the order details in exactly the same format as the [``larazon.shopping.OrderCart``](#larazon.shopping.OrderCart-response) servlet.

#### Parameters:

- **``id``**: The session ID of the purchase order (as described in [here](#larazon.shopping.OrderCart-sessionId))

#### Response:

- none

#### HTTP errors:

- **``400 (Bad Request)``**: If the ``id`` parameter is missing or no request is assigned to the specified session ID.

#### Sample request:

```
/LoadOrder?id=d778ef1c-dd9f-4e6c-9e21-7506135f7d8b
```

<a name="larazon.shopping.ClearOrders"></a>
### ``larazon.shopping.ClearOrders`` [⤴](#TOC)

``ClearOrders`` is merely an auxiliary servlet used by PRISE to completely undo persistent changes made by [``larazon.shopping.OrderCart``](#larazon.shopping.OrderCart). Usually, this involves deleting all records from one or more tables (depending on your implementation).

#### Parameters:

- none

#### Response:

- none (or rather irrelevant), but you must ensure that all order-related data is deleted during the execution of the servlet.

#### HTTP errors:

- none (→ Status Code 200)

#### Sample request:

```
/ClearOrders
```

<a name="Exercises3-4"></a>
## Exercises 3 & 4 [⤴](#TOC)

Exercises 3 and 4 are all about gathering and analyzing statistical data, including information on customer shopping behavior, the most common search terms (most frequent keywords in book search), the best-selling books, and much more. Needless to say, the acquiring and evaluation of these statistical data should have as little impact as possible on the overall performance of the online shop. For this reason, we conduct the statistical survey in two phases.

In the first phase, we collect only small data records (with little or no computational effort) and store these data sets in one or more "tracking tables". So whenever a customer searches for a book, adds an article to his or her shopping cart or completes an order, the system takes note of this event and creates a tracking record without further analysis.

In the second phase, the system performs the actual analysis of the gathered tracking data and updates the statistical information residing in some "summary tables". Obviously, this procedure requires more resources than data tracking and is therefore triggered only occasionally (e. g. once a day).

<a name="larazon.statistics.TrackingFilter"></a>
### ``larazon.statistics.TrackingFilter`` [⤴](#TOC)

The tracking filter is a servlet filter that is configured in the deployment descriptor to intercept any HTTP request directed to one of the Larazon servlets. This allows the tracking filter to transparently track requests and responses without the servlets noticing.

Whenever a request is addressed to one of the servlets [``larazon.search.SearchBooks``](#larazon.search.SearchBooks), [``larazon.shopping.AddToCart``](#larazon.shopping.AddToCart) or [``larazon.shopping.OrderCart``](#larazon.shopping.OrderCart), the tracking filter is supposed to create a persistent  tracking record in the database. The information contained in these tracking records depends on your implementation. However, make sure that you can at least enter the data requested in the [``larazon.statistics.ShowTrackingData ``](#larazon.statistics.ShowTrackingData) servlet.

#### Hints:

- The storage of redundant data for statistical purposes is entirely legitimate. In practice, statistical data can even be stored in separate databases at different sites (e. g. in a data warehouse), so that it is not always possible to join the data together. As an example in our scenario: You may only include book IDs in the tracking data and retrieve other book-related information (title, author, etc.) on demand (i. e. you must join with productive data). Or you may simply include all the information that is later required for statistical evaluation (even if it could be recovered from the production data) in the tracking data records.

<a name="larazon.statistics.ShowTrackingData"></a>
### ``larazon.statistics.ShowTrackingData`` [⤴](#TOC)

This is the servlet to retrieve the tracking data (collected by the tracking filter) and return it in JSON format.

#### Parameters:

- none

#### Response:

- The tracking data recorded by your system in the following JSON format (example):
  
  ```
  [
      {
        "timestamp": "2013-06-04 11:51:34.515",
        "sessionId": "5406a403-705e-4c69-a81a-9409aeece9da",
        "searchBooks": {
          "keywords": [],
          "numberOfResults": 12
        }
      },
      {
        "timestamp": "2013-06-04 11:52:30.41",
        "sessionId": "5406a403-705e-4c69-a81a-9409aeece9da",
        "searchBooks": {
          "keywords": ["fault"],
          "numberOfResults": 1
        }
      },
      {
        "timestamp": "2013-06-04 11:52:41.556",
        "sessionId": "5406a403-705e-4c69-a81a-9409aeece9da",
        "addToCart": {
          "bookId": 3,
          "price": 10.24
        }
      },
      {
        "timestamp": "2013-06-04 11:52:56.827",
        "sessionId": "5406a403-705e-4c69-a81a-9409aeece9da",
        "addToCart": {
          "bookId": 4,
          "price": 7.77
        }
      },
      {
        "timestamp": "2013-06-04 11:53:00.601",
        "sessionId": "5406a403-705e-4c69-a81a-9409aeece9da",
        "addToCart": {
          "bookId": 4,
          "price": 7.77
        }
      },
      {
        "timestamp": "2013-06-04 11:53:06.659",
        "sessionId": "5406a403-705e-4c69-a81a-9409aeece9da",
        "orderCart": {
          "email": "john@doe.com",
          "numberOfBooks": 3,
          "totalPrice": 25.78
        }
      }
  ]
  ```
  
- Each tracking record contains a **``"timestamp"``** and a **``"sessionId"``** field. Again, the timestamp must follow the format of [``java.sql.Timestamp.toString()``](https://docs.oracle.com/javase/1.5.0/docs/api/java/sql/Timestamp.html#toString()). The session ID is an arbitrary (but unique!) string.
- Depending on the type of tracking event, a record contains one of the following fields:
    * **``"searchBooks"``**: Represents a request to the [``larazon.search.SearchBooks``](#larazon.search.SearchBooks) servlet. Contains an array of keywords (empty if no keyword is specified) and the number of results (i. e. number of returned books).
    * **``"addToCart"``**: Represents a request to the [``larazon.shopping.AddToCart``](#larazon.shopping.AddToCart) servlet. Contains the ID of the book added and its price.
    * **``"orderCart"``**: Represents a request to the [``larazon.shopping.OrderCart``](#larazon.shopping.OrderCart) servlet. Contains the customer's e-mail address, the number of books ordered and the total price of the shopping cart.
- The array of tracking records is ordered chronologically (i. e. according to the time stamp of the tracking record).

#### HTTP errors:

- none (→ Status Code 200)

#### Sample request:

```
/ShowTrackingData
```

<a name="larazon.statistics.CalcStats"></a>
### ``larazon.statistics.CalcStats`` [⤴](#TOC)

A request to this servlet triggers the evaluation of the tracking data and merges them into the summary tables (or into the tables that you use to display statistical data in your webshop). Make sure that the tracking data is removed from the system, i. e. after calling ``/CalcStats``, [``larazon.statistics.ShowTrackingData``](#larazon.statistics.ShowTrackingData) must return an empty array of tracking records. This ensures that each tracking data record is only evaluated **once** for the statistical survey.

What this servlet does in detail depends on your implementation. You are encouraged to use any DB-related technology you need (helper views, functions, etc.). Take a look at the [``larazon.statistics.ShowStats``](#larazon.statistics.ShowStats) specification to see a superset of statistical information that interests us.

#### Parameters:

- none

#### Response:

- none

#### HTTP errors:

- none (→ Status Code 200)

#### Sample request:

```
/CalcStats
```

#### Hints:

- You can assume that there are **no active sessions** during execution of the ``CalcStats`` servlet. Otherwise, you would have to find out for some statistical values (such as the "purchase probability") which of the analyzed sessions are already timed out by the application server and which ones are still active (and could end in an order, for example).

<a name="larazon.statistics.ShowStats"></a>
### ``larazon.statistics.ShowStats`` [⤴](#TOC)

This servlet returns a JSON object with a number of interesting statistical values regarding the webshop. You do not have to provide all the information shown in the example to earn points. But when they are provided, they must of course be correct.

#### Parameters:

- none

#### Response:

- Statistical data about the webshop. A full-fledged JSON response could look like this:

  ```
  {
      "sessionStats": {
        "buyProb": 0.5,
        "buyProbNonEmptyCart": 0.75,
        "avgNumSearches": 1.8333333333333,
        "avgCartPrice": 44.52
      },
      "searchStats": {
        "avgNumResults": 4,
        "avgNumKeywords": 1.0909090909091
      },
      "top5Books": [
        {
          "rank": 1,
          "soldCopies": 3,
          "bookId": 2,
          "title": "Cooked: A Natural History of Transformation",
          "author": "Michael Pollan"
        },
        {
          "rank": 2,
          "soldCopies": 2,
          "bookId": 4,
          "title": "Joyland",
          "author": "Stephen King"
        },
        {
          "rank": 3,
          "soldCopies": 1,
          "bookId": 3,
          "title": "The Fault in Our Stars",
          "author": "John Green"
        },
        {
          "rank": 3,
          "soldCopies": 1,
          "bookId": 5,
          "title": "The Juicing Bible",
          "author": "Pat Crocker"
        },
        {
          "rank": 3,
          "soldCopies": 1,
          "bookId": 6,
          "title": "Silken Prey",
          "author": "John Sandford"
        },
        {
          "rank": 3,
          "soldCopies": 1,
          "bookId": 7,
          "title": "12th of Never",
          "author": "James Patterson"
        },
        {
          "rank": 3,
          "soldCopies": 1,
          "bookId": 10,
          "title": "Mom & Me & Mom",
          "author": "Maya Angelou"
        }
      ],
      "top5Keywords": [
        {
          "rank": 1,
          "numSearches": 6,
          "keyword": "of"
        },
        {
          "rank": 2,
          "numSearches": 2,
          "keyword": "the"
        },
        {
          "rank": 3,
          "numSearches": 1,
          "keyword": "a"
        },
        {
          "rank": 3,
          "numSearches": 1,
          "keyword": "fault"
        },
        {
          "rank": 3,
          "numSearches": 1,
          "keyword": "natural"
        },
        {
          "rank": 3,
          "numSearches": 1,
          "keyword": "bla"
        }
      ],
      "top5Carts": [
        {
          "rank": 1,
          "timestamp": "2013-06-04 12:40:47.714",
          "email": "testEmail",
          "totalPrice": 92.13,
          "numBooks": 6
        },
        {
          "rank": 2,
          "timestamp": "2013-06-04 13:25:29.134",
          "email": "myEmail",
          "totalPrice": 25.78,
          "numBooks": 3
        },
        {
          "rank": 3,
          "timestamp": "2013-06-04 15:49:51.468",
          "email": "testEmail",
          "totalPrice": 16.25,
          "numBooks": 1
        }
      ],
      "top5Buyers": [
        {
          "rank": 1,
          "turnover": 108.38,
          "email": "testEmail",
          "avgOrderPrice": 54.19,
          "totalNumBooks": 7,
          "avgNumBooks": 3.5
        },
        {
          "rank": 2,
          "turnover": 25.78,
          "email": "myEmail",
          "avgOrderPrice": 25.78,
          "totalNumBooks": 3,
          "avgNumBooks": 3
        }
      ]
  }
  ```
  
- **``"sessionStats"``**: Statistical information about sessions.
    * **``"buyProb"``**: Probability of purchase; Probability of a session leading to an order (keep in mind that some customers only browse through the shop without buying).
    * **``"buyProbNonEmptyCart"``**: Probability of purchase after the customer has already placed **at least one** item in the shopping cart (this value is clearly higher than ``"buyProb"``).
    * **``"avgNumSearches"``**: Average number of book searches during a session.
    * **``"avgCartPrice"``**: Average (total) price of the shopping cart. Note that a shopping cart that is **not** ordered at the end of the process is still **taken into account** when calculating this value. In this regard, a session consisting of search requests only creates an **empty shopping cart** with a value of 0.00.
- **``"searchStats"``**: Statistical information about book searches.
    * **``"avgNumResults"``**: Average number of returned books per search request ("searches" without keywords count as well).
    * **``"avgNumKeywords"``**: Average number of keywords per search request (it counts 0 for a search without keywords).
- **``"top5Books"``**: Top 5 books in terms of the number of copies sold.
- **``"top5Keywords"``**: Top 5 keywords measured by the number of search requests they appear in. The empty keyword (or string) does not count.
- **``"top5Carts"``**: Top 5 shopping carts (which are finally **ordered**) measured by their total price. You could also say that these are the top 5 orders.
- **``"top5Buyers"``**: Top 5 buyers (identified by their email address) based on their total turnover (how much money have they ever spent in the webshop?).
    * **``"avgOrderPrice"``**: Average shopping cart price that this buyer has ordered.
    * **``"totalNumBooks"``**: Total number of books this buyer has ordered in the webshop.
    * **``"avgNumBooks"``**: Average number of books purchased by the buyer per order.

#### HTTP errors:

- none (→ Status Code 200)

#### Sample request:

```
/ShowStats
```

#### Remarks concerning the top 5 rankings:

- If several items have the same value for the determining field, they have the same rank.
- If two or more items have the same rank, the order in which they appear in the array is inconclusive/irrelevant.
- If there are not sufficiently many searches/buyers/orders etc., the top 5 array has less than 5 entries.
- On the other hand, if items share the same rank, the top 5 array can even have more than 5 entries (imagine there are three elements with rank 5, then this array has 7 elements).

<a name="larazon.statistics.ClearStats"></a>
### ``larazon.statistics.ClearStats`` [⤴](#TOC)

Similar to [``larazon.shopping.ClearOrders``](#larazon.shopping.ClearOrders), this servlet is needed by PRISE to reset the statistics back to their original state. Ensure that you delete all tracking data and reset all summary tables.

#### Parameters:

- none

#### Response:

- none

#### HTTP errors:

- none (→ Status Code 200)

#### Sample request:

```
/ClearStats
```
