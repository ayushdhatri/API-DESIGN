###### How to Filter Data #########
- Let's say you request for 
  - GET api/v1/books
  - But let's say you want a book of specific author then in that case you can pass as query parameter
  - GET api/v1/books?author=ayush
  - This is done with the help of server side rendering

- Range Filtering:
  - Lets say you want to fetch product with price range between 2000 and 5000
  - GET api/v1/products?price_gte=2000&price_lte=5000
  - Let's say that a particular field have more than 1 value then in that case your api will be 
  - GET api/v1/books?status=published,upcoming&language=EN
