The current project structure is just a draft. After getting comfortable with Spring, package refactor will be done.

```
    pranava@ubuntu:~/velocity/src/main$ pwd
    /user/pranava/velocity/src/main
    pranava@ubuntu:~/velocity/src/main$ tree
    
    .
    ├── java                                        # Java files
    ├── kotlin                                      # Kotlin files
    │   └── com                                     
    │       └── velocity                                        
    │           ├── VelocityApplication.kt          # Main class                      
    │           ├── config                          # DB configs. (Temporary)        
    │           │   └── MongoConfig.kt                                 
    │           ├── controller                      # Entry point of API (Apart from filters)              
    │           │   ├── AuthController.kt                                  
    │           │   └── UserController.kt                                   
    │           ├── dao                             # Access point for all repository (DB and network calls)    
    │           ├── db                              # Datebase     
    │           │   ├── doc                         # Collection models        
    │           │   └── repo                        # Base Reposiotries to access collections            
    │           ├── model                                   
    │           │   ├── ERole.kt                    # Static predefined roles               
    │           │   └── payload                     # Request/Response models            
    │           │       ├── request                 # Request models                 
    │           │       └── response                # Response models                     
    │           ├── security                        # Spring security related modules            
    │           │   ├── WebSecurityConfig.kt        # Route - authentication/authorization configs                            
    │           │   ├── jwt                         # JWT related classes         
    │           │   └── service                     # Secuirty support services (UserDetailsService implementations)           
    │           └── service                         # Application business logics       
    └── resources                                   # All the Spring configuration files
        └── application.properties                  # Application properties (Like MongoDB connection URL, JWT secret key)
        
    ```