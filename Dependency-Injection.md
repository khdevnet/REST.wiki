1. Conventions over configuration
2. Object scopes 
   - Request only for web
   - Transient default scope ninject doesn't control live of the object and they Garbage collected if needed
   - InSingelton or Constant
   - Named scope
   - Attribute scope
   - Custom scope can defined to specific object
3. Providers can bind to any object and do some configuration before object created for example we can bind to string 
   