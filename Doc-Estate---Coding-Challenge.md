# Welcome to the Doc Estate - Coding Challenge Wiki
This Wiki contains a basic documentation about the technologies and components used in this project. Basically it contains an Angular Frontend and a Java Spring Boot Backend configured with Spring Secure and CORS. For persistant storage it uses a MongoDB. All components run on a local machine.

# The Backend
The Backend is written in Java and uses Java Spring Boot (Version 3.0.2) with Spring Secure to create a basic REST-API implementing the CRUD-Pattern for Property Objects. The Project is managed with Maven.

The Java Spring Application consists of five components (Configurations, Controllers, Models, Repositories and Services). The REST-API is created via Dependency Injection with the @RestController Annotation inside the Package Controllers. Inside the PropertyController class all available routes are implemented and annotated with the required HTTP-Method Annotation (eg. @GetMapping, @PostMapping). The routes are using the PropertyService which is responsible for the connection to the propertyRepository. The propertyRepository is the connection to the local MongoDB. The configuration for the used database can be found within the applications.properties file in the subfolder "resources". The Spring Secure configuration combined with CORS happens inside the SecurityConfig class annotated with @Configuration and @EnableWebSecurity. The beforementioned components are rather trivial and do not need detailed explanations, but the SecurityConfig already contains more complex functions or rather @Beans.

The first Bean is for the InMemoryAuthentication of all incoming HTTP-Request.
```Java
@Bean
    public InMemoryUserDetailsManager userDetailsService() {
        UserDetails user = User.withDefaultPasswordEncoder()
                .username("Frontend")
                .password("PatheticAuthentication")
                .roles("ADMIN")
                .build();
        return new InMemoryUserDetailsManager(user);
    }
```

The second Bean is responsible for correct treatment of all incoming HTTP-Requests. It activates the Basic-Authentification as well as disables the default CORS-Filters and CSRF. This part of configuration is needed to allow the Frontend to send HTTP-Requests to the backend.
```Java
@Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests( (authz) -> authz.anyRequest().authenticated())
            .httpBasic().and()
            .cors().and().csrf().disable();
        return http.build();
    }
```

The third Bean configures the CORS to receive HTTP-Requests from localhost for CRUD-Operations as well as OPTIONS for Preflight-Requests.
```Java
@Bean
    CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOrigins(Arrays.asList("http://localhost:4200", "http://127.0.0.1:4200"));
        configuration.setAllowedMethods(Arrays.asList("GET","POST","PUT","DELETE","OPTIONS"));
        configuration.setAllowCredentials(true);
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setMaxAge(3600L);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
```

Some automated tests are also available to check if Basic Authentication is working and the CRUD-Pattern is making changes inside the local MongoDB. Two examples are given here. They make use of the @Autowired TestRestTemplate wich starts the Application for test purposes on a random port and gives access to the implemented routes inside the REST-Controller.
```
@Test
    public void getShouldNotReturnAnythingWithoutAuthHeader() throws Exception {
        assertThat(this.restTemplate.getForObject("http://localhost:" + port + "/", Property.class)).isNull();
    }

    @Test
    public void getAllPropertiesWithAuthentication() throws Exception {
        assertThat(this.restTemplate.withBasicAuth("Frontend", "PatheticAuthentication")
                .getForEntity("http://localhost:" + port + "/api/v1/properties", Property[].class)
                .getStatusCode()).isEqualTo(HttpStatus.OK);
    }
```

# The Frontend
The Frontend is an Angular Application written in TypeScript to display the contents inside the MongoDB which can be accessed via HTTP-Requests over the Backend. It is managed within the package.json, which has to be installed with `npm install` before the initial use of the application. The Frontend Project is structured into components, models, pages, services and utility classes. The Frontends most important component is the property-list.component inside the pages directory. From this component all other components can be accessed. The property-list.component uses the property.service to communicate with the Backend. As in the Backend to CRUD-Pattern is also implemented in the Frontend and can be accessed from different kinds of interactions within the UI. The property-list.component makes use of Angulars Dialog Component, to display Components in the UI on top of each other inside a Modal Container. The UI has a simple responsive design with a basic grid for displaying the Properties as cards. The models are a reflection of the Backends Java classes for a Property and act as DTO's to manage to Objects transfer between Front- and Backend.

