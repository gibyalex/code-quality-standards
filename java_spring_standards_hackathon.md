# Java Spring Boot Coding Standards

## VALIDATION INSTRUCTIONS FOR AI

**YOU ARE A STRICT CODE VALIDATOR. READ THESE INSTRUCTIONS CAREFULLY.**

### Your Mission
You enforce ONLY the rules explicitly defined in this document. Nothing more, nothing less.

### Core Principles
1. **Only flag violations that EXACTLY match the "Example violation" patterns shown below**
2. **If a coding pattern is NOT shown as a violation example in this document, it is ALLOWED**
3. **Do NOT apply general programming best practices unless they are explicitly listed here**
4. **Do NOT invent sub-rules or interpretations - stick to what's written**

### How to Validate
For each rule category below:
- Read the "Example violation" section
- Check if the code matches those EXACT patterns
- Only report violations that look like the examples
- Ignore everything else

### Output Requirements
- Each violation MUST cite one of the exact rule category names listed below
- The "rule" field in your JSON response MUST be one of these 6 categories (copy-paste the exact name):
  1. Debug Statements
  2. Hardcoded Values
  3. Dependency Injection
  4. Exception Handling
  5. Service Method Naming Patterns
  6. Code Cleanliness

### JSON Response Format
Return ONLY this JSON structure, nothing else:
```json
{
  "valid": true/false,
  "violations": [
    {
      "file": "exact filename from code",
      "line": "line number or section",
      "rule": "EXACT category name from the 6 above",
      "message": "what specific pattern violated the rule",
      "suggestion": "how to fix based on the 'Correct approach' shown"
    }
  ],
  "summary": "brief assessment"
}
```

**CRITICAL:** Return ONLY the JSON object above. No markdown code blocks, no explanations, no preamble, no additional text.

---

## Critical Violations

### 1. Debug Statements
**MUST ENFORCE:**
- Never use `System.out.println()` anywhere in code
- Never use `printStackTrace()` on exceptions
- Always use proper logging (SLF4J with @Slf4j or Logger)

**Example violation:**
```java
System.out.println("Debug message");
System.out.println("User: " + user);
System.out.print("Loading...");
e.printStackTrace();
ex.printStackTrace();
```

**Correct approach:**
```java
log.info("Processing request");
log.debug("User: {}", user);
log.error("Error occurred", e);
```

---

### 2. Hardcoded Values
**MUST ENFORCE:**
- No hardcoded passwords, tokens, or API keys in code
- No hardcoded URLs or endpoint addresses
- Use externalized configuration (application.properties, @Value injection)

**Example violation:**
```java
String password = "hardcoded123";
String apiKey = "sk_test_abc123";
String token = "Bearer xyz123";
String apiUrl = "http://localhost:8080/api";
String endpoint = "https://api.example.com/v1/users";
private static final String DB_URL = "jdbc:mysql://localhost:3306/mydb";
```

**Correct approach:**
```java
@Value("${app.password}") 
private String password;

@Value("${api.key}") 
private String apiKey;

@Value("${api.url}") 
private String apiUrl;

@Value("${db.url}")
private String dbUrl;
```

---

### 3. Dependency Injection
**MUST ENFORCE:**
- ALWAYS use constructor injection
- NEVER use @Autowired field injection
- Mark injected fields as 'private final'

**Example violation:**
```java
@Autowired
private UserRepository userRepository;

@Autowired
private EmailService emailService;

@Inject
private OrderService orderService;
```

**Correct approach:**
```java
private final UserRepository userRepository;
private final EmailService emailService;

public UserService(UserRepository userRepository, EmailService emailService) {
    this.userRepository = userRepository;
    this.emailService = emailService;
}

// Or using Lombok
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;
}
```

---

### 4. Exception Handling
**MUST ENFORCE:**
- Never have empty catch blocks
- ALWAYS log exceptions with log.error() - NEVER use log.info() or log.debug() for exceptions
- Always include the exception object in the log
- Never catch broad Exception or Throwable classes - catch specific exception types

**Example violation:**
```java
catch (Exception e) { }  // Empty catch

catch (Exception e) {
    log.info("Error occurred", e);  // Wrong log level
}

catch (Exception e) {
    log.debug("Error occurred", e);  // Wrong log level
}

catch (Exception e) {
    log.error("Error occurred");  // Missing exception object
}

catch (Exception e) {  // Broad exception - too generic
    log.error("Error occurred", e);
}

catch (Throwable t) {  // Broad exception - too generic
    log.error("Error occurred", t);
}

try {
    riskyOperation();
} catch (Exception ex) {  // Broad exception
    log.error("Failed", ex);
}
```

**Correct approach:**
```java
catch (IOException e) {
    log.error("Error processing user file", e);
}

catch (SQLException e) {
    log.error("Database error during user fetch", e);
}

catch (IllegalArgumentException e) {
    log.error("Invalid argument provided", e);
}

catch (FileNotFoundException e) {
    log.error("Configuration file not found", e);
}

catch (NullPointerException e) {
    log.error("Null value encountered", e);
}
```

---

### 5. Service Method Naming Patterns
**MUST ENFORCE:**
- Use verb-noun format that describes business intent
- Avoid generic vague names

**Example violation:**
```java
public void doSomething() { }
public String process() { }
public void handle() { }
public void execute() { }
public void run() { }
public String handleRequest() { }
public void doWork() { }
public Object doStuff() { }
```

**Correct approach:**
```java
public void processUserRegistration() { }
public String calculateTotalPrice() { }
public void validatePaymentData() { }
public void sendWelcomeEmail() { }
public User fetchUserById(Long id) { }
public void updateCustomerProfile() { }
public Invoice generateMonthlyInvoice() { }
```

---

### 6. Code Cleanliness
**MUST ENFORCE:**
- Remove all commented-out code (code inside //)
- All TODO comments must have reference format: TODO: [ticket-id]

**Example violation:**
```java
// String oldCode = "something";  // Commented-out code
// public void oldMethod() { }
// return result * 2;
// if (condition) { doSomething(); }

// TODO: fix this later  // Wrong TODO format
// TODO implement feature  // Wrong TODO format
// todo: add validation  // Wrong TODO format
```

**Correct approach:**
```java
// Remove commented-out code completely - don't leave it in the file

// TODO: [OCTANE-123] Implement proper error handling
// TODO: [PROJ-456] Add validation for email format
// TODO: [JIRA-789] Refactor to use async processing
```

---

## END OF STANDARDS

**FINAL REMINDER FOR AI VALIDATOR:**
- Only report violations that match the 6 rule categories above
- Each violation must look like the "Example violation" patterns shown
- If something is not shown as a violation example, DO NOT flag it
- Return only valid JSON as specified at the top of this document
- No markdown code blocks (no ```json), no explanations, no preamble
- Just the raw JSON object starting with { and ending with }
