# Shop — Web Services M2 SIA

Lab 1: the Inventory service, behind two doors.

## Run it

    python -m uvicorn services.inventory.main:app --reload --port 8000

## Questions

1. In section 3, what status line did `DELETE /products/42` return, and what did
   the `allow` header say? Why that answer rather than a 404?

   The status line was `HTTP/1.1 405 Method Not Allowed`, and the header said
   `allow: GET`. It is not a 404 because the resource exists: `/products/42`
   matches a route and product 42 is in stock. What the service refuses is the
   method, not the URL. A 404 would tell the client "nothing lives here", which
   is false; the 405 says "this is here, but you cannot delete it", and `allow`
   lists what it can do instead.

2. In section 4.5 the SOAP call failed. What did the HTTP status line say? Name one
   piece of infrastructure that is misled by it, and what it does wrong as a result.

   The status line said `HTTP/1.1 200 OK`, with `content-type: application/soap+xml`.
   The failure exists only inside the body, as an `env:Fault` saying "No product 99".
   A monitoring dashboard is misled: it reads status codes, not XML, so it counts
   this call as a success and the error rate stays at zero while clients are
   failing. (A cache or a proxy makes the same mistake: it sees a 200 and treats
   the fault as a normal answer.)

3. Which of the two doors could a colleague use tomorrow without asking you anything?
   List precisely what they would need in each case.

   The REST door. They need only the base URL, `http://127.0.0.1:8000`: `/docs`
   is generated from the code and lists the routes, the methods and the
   `product_id` parameter (an integer, in the path, required), and failures
   arrive as ordinary status codes (404, 405, 422). One limit: `/docs` does not
   yet describe what a product contains (the example for 200 is `"string"`), so
   they would learn the fields by calling it once.

   For the SOAP door they would need the URL `/ProductService`, the fact that
   every call is a `POST` with `Content-Type: application/soap+xml`, the envelope
   structure, both namespaces (`http://www.w3.org/2003/05/soap-envelope` and
   `http://shop.example.com/`), the element names (`GetProduct`, `id`, and
   `GetProductResponse` with its fields), and the rule that an error comes back
   as an `env:Fault` under a 200. None of this is published by the service: there
   is no WSDL, so I would have to send them `requests/get-product.xml` or explain
   it myself.
