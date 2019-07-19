## Common issues while using Spring to create a web project
#### 1.The annotation @SpringBootApplication is disallowed for this location
This is happening while I tried to set the app in "yuehe-web" project:

    package com.yuehe.app;
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;
    import org.springframework.context.annotation.ComponentScan;
    
    public class YueHeMain {
    	@SpringBootApplication
    	public static void main(String[] args) {
    		// TODO Auto-generated method stub
    		 SpringApplication.run(YueHeMain.class, args);
    	}
    
    }

The root cause is it should be put before the class declaration statement, like this:

    @SpringBootApplication(scanBasePackages = {"com.yuehe.app.controller", "com.yuehe.app.action"})
    public class YueHeMain {
    	public static void main(String[] args) {
    		// TODO Auto-generated method stub
    		 SpringApplication.run(YueHeMain.class, args);
    	}
    
    }

#### 2. port 8080 has been taken by jenkins, so need to change it to other port, like 8090


    1. Go to the directory where you installed the Jenkins (In default, it is under Program Files/Jenkins)
    2. Open the Jenkins.xml
    3. Search --httpPort=8080 and replace the 8080 with the new port number that you wish

#### 3. how to change the default port for spring tomcat

    Properties files are used to keep ‘N’ number of properties in a single file to run the application in a different environment. In Spring Boot, properties are kept in the application.properties file under the classpath.

    The application.properties file is located in the src/main/resources directory. The code for sample application.properties file is given below −
    
    server.port = 9090
    spring.application.name = YueHeMain
    
    Note that in the code shown above the Spring Boot application demoservice starts on the port 9090.
    
    
####  4.time zone error while start up tomcat

    java.sql.SQLException: The server time zone value '�й���׼ʱ��' is unrecognized or represents more than one time zone. You must configure either the server or JDBC driver (via the serverTimezone configuration property) to use a more specifc time zone value if you want to utilize time zone support.
    	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:129) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:97) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:89) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:63) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	at com.mysql.cj.jdbc.exceptions.SQLError.createSQLException(SQLError.java:73) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	at com.mysql.cj.jdbc.exceptions.SQLExceptionsMapping.translateException(SQLExceptionsMapping.java:76) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	at com.mysql.cj.jdbc.ConnectionImpl.createNewIO(ConnectionImpl.java:835) ~[mysql-connector-java-8.0.16.jar:8.0.16]
    	
change application.properties file with
    
    spring.datasource.url=jdbc:mysql://localhost:3306/yuehedb?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC
    
    


Apparently, to get version 5.1.33 of MySQL JDBC driver to work with UTC time zone, one has to specify the serverTimezone explicitly in the connection string.



#### 5.Failed to create query for method public abstract void com.yuehe.app.repository.interfaces.BeautifySkinItemRepository.delete(java.lang.String)! No property delete found for type BeautifySkinItem!

    org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'beautifySkinItemController': Unsatisfied dependency expressed through field 'beautifySkinItemRepository'; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'beautifySkinItemRepository': Invocation of init method failed; nested exception is java.lang.IllegalArgumentException: Failed to create query for method public abstract void com.yuehe.app.repository.interfaces.BeautifySkinItemRepository.delete(java.lang.String)! No property delete found for type BeautifySkinItem!

No delete(String s) method defined in interface, you have to use delete(int i) or define it yourself


#### 6. How to check a port is in use

     run cmd as adminstrator
     C:\> netstat -a -b
     
     
     
####     7.Error creating bean with name 'org.springframework.transaction.annotation.ProxyTransactionManagementConfiguration': 
    
    Initialization of bean failed; nested exception is org.springframework.beans.factory.NoSuchBeanDefinitionException: No bean named 'org.springframework.context.annotation.ConfigurationClassPostProcessor.importRegistry' available


This is usually caused by copying the existing Spring based project to Spring boot which is using auto-configuration, so the bean binding is different, you don't need to write all kinds of resolver or controller, it all can be configured by "application.properties"


#### 8. Frong-end using Thymeleaf to load css or js file, the css or js files can't be loaded 
    
    even when it can be loaded when you look at the source code and ctrl+click to it. but the firefox developer concole will show "style sheet could not be loaded spring boot" 
    The main point is that there is a difference how files (.html, .css) are stored in your JAR file (or in your source code) and how they are served by HTTP server. As far as I see you are using thymeleafs and therefore (my guess again), your HTML template files can be served for different kind of URLs (like /, /book/23 etc.) and therefore I don't recommend to address CSS files with relative URLs (as you did).

    As CSS files are stored in static directory, they should be automatically served by spring boot for /** pattern, ie. if you don't use any context path, your CSS should have following URL: /css/main.css.
    
    If you want to be very correct and be prepared that your web application can be in different "context", you should use something like <link rel="stylesheet" th:href="@{/css/main.css}">
    
    see the below:
           <!--link href="../static/css/bootstrap.min.css" rel="stylesheet" media="screen" th:href="@{/static/css/bootstrap.min.css}"/-->
       <link rel="stylesheet" th:href="@{/css/core.css}">
       <link rel="stylesheet" th:href="@{/css/bootstrap.min.css}">
        <script type="text/javascript"  th:src="@{/js/jquery.min.js}"></script>
           <script type="text/javascript"  th:src="@{/js/bootstrap.min.js}"></script>
    <!--link href="../static/css/core.css" rel="stylesheet" media="screen" th:href="@{/static/css/core.css}" />
    <script src="../static/js/jquery.min.js" th:src="@{/static/js/jquery.min.js}"></script>
    <script src="../static/js/bootstrap.min.js" th:src="@{/static/js/bootstrap.min.js}"></script-->
    
    
    
####     9. after login and click to certain functional page, it keep redirecting to the home page "/".
    I've been looking for "spring boot- keep redirecting to the home page"  for days, turns out it's this meta element in the html file did the damage
     <meta http-equiv="refresh" content="30; URL=/">

####  10. CSS file blocked: MIME type mismatch (X-Content-Type-Options: nosniff)

    this one is caused by the same issue as item 8, the fix is to just remove the related path. see as below:
    Wrong one:
     <link rel="stylesheet" media="screen" th:href="@{../static/css/bootstrap.min.css}"/>
    <link rel="stylesheet" media="screen" th:href="@{../static/css/core.css}" />
    <script type="text/javascript" th:src="@{../static/js/jquery.min.js}"></script>
    <script type="text/javascript" th:src="@{../static/js/bootstrap.min.js}"></script>
    
    Right one:
    <link rel="stylesheet" media="screen" th:href="@{/css/bootstrap.min.css}"/>
    <link rel="stylesheet" media="screen" th:href="@{/css/core.css}" />
    <script type="text/javascript" th:src="@{/js/jquery.min.js}"></script>
    <script type="text/javascript" th:src="@{/js/bootstrap.min.js}"></script>
    
    
    
####     11. spring boot Invalid CSRF token found for http://localhost:9090/BeautifySkinItem  while trying to add a beautify skin item.

    Invalid or missing CSRF token. This error message means that your browser couldn't create a secure cookie, or couldn't access that cookie to authorize your login. This can be caused by ad- or script-blocking plugins, but also by the browser itself if it's not allowed to set cookies.
    
    
    Root cause: see [here](https://docs.spring.io/spring-security/site/docs/5.0.0.M3/reference/htmlsingle/#csrf)
    
    If you are using Spring MVC <form:form> tag or Thymeleaf 2.1+ and are using @EnableWebSecurity, the CsrfToken is automatically included for you (using the CsrfRequestDataValueProcessor).
    
    You need to add 
    <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}" />  to your html file that doing update operation.
    We use Thymeleaf to automatically add the CSRF token to our form. If we were not using Thymleaf or Spring MVCs taglib we could also manually add the CSRF token using <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>. 
    Make sure the html form in your themeleaf template uses "th:action"
    <form th:action="@{/youractionurl}"> 
     ... input tags
    </form>
    
    This automatically inserts _csrf token like this
    
    <input type="hidden" name="_csrf" value="4568ad84-b300-48c4-9532-a9dcb58366f3" />


#### 12. Suddenly all the css file can't be applied, see below error:

    SyntaxError: expected expression, got '<'jquery.min-26aae2f13dc332df6e6f01e6657a03a0.js:1
    
    It took me a day to find out who did the damage, which is really hard to find, see as below: 
    in "UserController.java", I added 
       @RequestMapping
       public String viewUserProfile() {
            return "user/profile";
        }
        
        I don't understand why it cause the error, will need to further investigate.
        
        
        
    also, if you messed up with your git source, and got another webMvcConfiguration class which has @configuration and @EnableWebSecurity all kinds of stuff, it won't apply the css either. 
    
    
####     13, if you see spring jpa or hibernate related issue, probably because you didn't start your configured database, in my case, I didn't start mysql
    
    adding this to application.properties  can help dignosis the issue: 
    spring.jpa.database=mysql
    
    
####     14, Caused by: org.thymeleaf.exceptions.TemplateProcessingException: Exception evaluating SpringEL expression: "cosmeticShop.description" (template: "user/cosmeticShop" - line 48, col 8)

    this is a really weird issue cause I checked the entity class CosmeticShop.java, it does have this "description" field, finally, found out its getter method has the wrong method name as getdescription() which should be getDescription(), this would cause Spring boot didn't recognize this "description" field in frontend html file, hence you see the error.
    
    
    
####     15. even I added "@Id" in the front of field "id", still shows No identifier specified for entity: com.yuehe.app.entity.Client

    
     Error creating bean with name 'entityManagerFactory' defined in class path resource [org/springframework/boot/autoconfigure/orm/jpa/HibernateJpaConfiguration.class]: Invocation of init method failed; nested exception is org.hibernate.AnnotationException: No identifier specified for entity: com.yuehe.app.entity.Client
    Root cause: I used the wrong Id class
    import javax.persistence.Id;  -- correct one
    org.springframework.data.annotation.Id; --wrong one
    
    
    
####   16  @Column(s) not allowed on a @ManyToOne property:

    	//@Column(name="shop_id")
    	private String cosmeticShopName;  not a real column in table "client", this field is just a DTO field to be seen in the view
    	
    	
####     17 @OneToOne or @ManyToOne on com.yuehe.app.entity.Client.cosmeticShopName references an unknown entity: java.lang.String

    it should be a Entity Class not the column name of the table
    private String cosmeticShopName; -- wrong
    private CosmeticShop cosmeticShop; --correct
    
    
####     18. Can't get anything from join table with below sql:
    	@Query("SELECT new com.yuehe.app.dto.ClientShopDto(c.id,c.name, s.name, c.age, c.gender,c.symptom) "
			+ "FROM CosmeticShop s INNER JOIN s.clients c")
       
       RootCause: it has to use the Client entity class's field "shopId" which match to table client "shop_id" as the value of "mappedBy", not id
       
       @OneToMany(targetEntity = Client.class, mappedBy = "shopId", orphanRemoval = false, fetch = FetchType.LAZY)
	private Set<Client> clients;


#### 19 if you find your html page won't show and keep loading, but there is no error in the log, probably you opened some database connection that locked the operation, you just need to close it and do it again


#### 20. when you try to use a composite key for your table, it's compliated and not suggest to do it, just add another primary key or you can just learn JPA2 thoroughly（spent one day on it and failed)

#### 21. After using maven to package the war file and run the war by "java -jar yuehe-web-1.0.war", when accessing the home or any other html page, it shows below error:

        org.thymeleaf.exceptions.TemplateInputException: Error resolving template [home/homeNotSignedIn.html], template might not exist or might not be accessible by any of the configured Template Resolvers  
        
        
        
        after debug, it can sure that the problem lies on 
        <div th:replace="~{fragments/test :: header}">Header</div>,  th:replace might not work in a jar
         the root cause it is you need to add .html postfix into the fragments/test,   it needs to be <div th:replace="~{fragments/test.html :: header}">Header</div> 
        You also need to change the Controller class to return something like "user/client.html"  instead of "user/client", somehow when you packaged into a jar or war file, thymeleaf can't parse it to a html file if you don't add a postfix ".html"
        
        
        
#### 22 When using thyleamf to access the value from controller, you need to use related  th:xx syntact to access it

        for instance, if it's hidden input, should be 
         <input id="salePageNumber" type="hidden" th:value="${salePage.number}">
         Not
          <input id="salePageNumber" type="hidden" value="${salePage.number}">
          
          Otherwise you'll get a literal string name of ${salePage.number}
          
          
####  23 in Javasript it won't treat the literal String "true" or “false" as boolean type, you need to make the conversion or just compare the String

        
          var sortDesc = $('#sortDesc').val(); //Here it returns a String type of "true" or "false", it's different with boolean true or false  
        ((sortDesc=="true")?'asc':'desc');
        
        
####  24. Spring JPA 中文排序问题

    I can't find any way to do the sorting for Chinese character, there is some way to do it by hibernate, but it bypassed all the good utilities of Spring JPA brought. 
    anyway, I tried changed the mysql table's character code to "gbk", doesn't working, tried using JPASort.unsafe(sortDirection,convert(p.name,gbk)), not working due to Spring won't recongnize the sql  
    at the end, I just changed the character code of the chinese characters column to gbk and it works
    
    ALTER TABLE `yuehedb`.`employee` 
    CHANGE COLUMN `name` `name` VARCHAR(20) CHARACTER SET 'gbk' COLLATE 'gbk_bin' NULL DEFAULT NULL ;
    
    
    so you just need to change the character code of the  column which includes chinese characters of the table to “gbk", it's all done
