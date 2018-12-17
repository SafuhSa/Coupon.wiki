# Frontend Routes
components are 
* Root
  * App
     * NavBar
     * ProductsIndexContainer
     * ProductShowContainer
     * CartShowContainer
     * createUserContainer.
     * listNewProductContainer
     * root

The following routes, defined in App, will render components between NavBar and Footer
* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /products
  * ProductsIndex
    * ProductIndexItem  
* /users/:userId
  * ProfileComponent
     * order(cart)   
* /products/new
  * ListNewProductForm
* /products/:productId
  * ProductShow

// need some help here with routes!!