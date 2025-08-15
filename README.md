# Dependency Injection Framework - Learning Project

This project demonstrates the evolution and implementation of dependency injection patterns in Java, from basic approaches to a custom IoC container framework. It's designed as an educational tool to understand how dependency injection works under the hood.

## 🎯 Project Overview

The project is divided into two main parts:
- **Part 1**: Traditional dependency injection approaches and Spring Framework usage
- **Part 2**: Custom mini IoC container framework implementation

## 🏗️ Architecture

### Core Business Logic
The project implements a simple business scenario with:
- **Data Access Layer**: `IDao` interface and `DaoImpl` implementation
- **Business Logic Layer**: `IMetier` interface and `MetierImpl` implementation
- **Application Layer**: Various main classes demonstrating different DI approaches

## 📁 Part 1: Traditional Approaches & Spring Framework

### 1. Static Instantiation (`AppStatic.java`)
```java
DaoImpl dao = new DaoImpl();          // Explicit instantiation
MetierImpl metier = new MetierImpl();
metier.setDao(dao);                   // Manual injection
```
**Characteristics**: Tight coupling, hard to test, difficult to modify

### 2. Dynamic Instantiation (`AppDynamic.java`)
```java
// Uses reflection and configuration file
Properties props = new Properties();
String daoClass = props.getProperty("dao.class");
Class<?> cDao = Class.forName(daoClass);
Object dao = cDao.getDeclaredConstructor().newInstance();
```
**Characteristics**: Configuration-driven, uses reflection, more flexible

**Configuration** (`config.txt`):
```properties
dao.class=com.example.didemo.dao.DaoImpl
metier.class=com.example.didemo.metier.MetierImpl
```

### 3. Spring XML Configuration (`XmlMain.java`)
```java
ApplicationContext ctx = new ClassPathXmlApplicationContext("applicationContext.xml");
IMetier metier = ctx.getBean(IMetier.class);
```
**Configuration** (`applicationContext.xml`):
```xml
<beans>
    <bean id="dao" class="com.example.didemo.dao.DaoImpl"/>
    <bean id="metier" class="com.example.didemo.metier.MetierImpl">
        <property name="dao" ref="dao"/>
    </bean>
</beans>
```

### 4. Spring Annotation Configuration (`AnnoMain.java`)
```java
@ComponentScan(basePackages = "com.example.didemo")
var ctx = new AnnotationConfigApplicationContext(AnnoMain.class);
IMetier metier = ctx.getBean(IMetier.class);
```
**Characteristics**: Component scanning, automatic bean discovery

## 🚀 Part 2: Custom IoC Container Framework

### Framework Architecture

#### Core Components
- **`ApplicationContext`**: Interface defining container operations
- **`SimpleContainer`**: Main container implementation
- **`BeanDefinition`**: Bean metadata storage
- **`AnnotationApplicationContext`**: Annotation-based configuration
- **`XmlApplicationContext`**: XML-based configuration

#### Supported Injection Types
1. **Constructor Injection**: `@Inject` on constructor
2. **Field Injection**: `@Inject` on fields
3. **Setter Injection**: `@Inject` on setter methods

### Custom Annotations

#### `@Component`
```java
@Component("beanName")  // Optional name, defaults to class name
public class MyClass { }
```

#### `@Inject`
```java
@Inject
private IDao dao;  // Field injection

@Inject
public MyClass(IDao dao) { }  // Constructor injection

@Inject
public void setDao(IDao dao) { }  // Setter injection
```

### Configuration Approaches

#### XML Configuration (`beans.xml`)
```xml
<beans>
    <bean id="dao" class="com.example.app.DaoImpl"/>
    <bean id="metier" class="com.example.app.MetierImpl"/>
</beans>
```

#### Annotation Configuration
```java
// Automatic component scanning
AnnotationApplicationContext ctx = new AnnotationApplicationContext("com.example.app");
```

### Container Features
- **Singleton Management**: Automatic singleton pattern
- **Type Resolution**: Bean resolution by type or ID
- **Dependency Resolution**: Automatic dependency injection
- **Reflection-based**: Uses Java reflection for dynamic instantiation

## 🛠️ Technology Stack

- **Java 17**
- **Spring Boot 3.5.4**
- **Maven** (with Maven Wrapper)
- **JAXB** (for XML parsing in custom framework)
- **Java Reflection API**

## 📋 Prerequisites

- Java 17 or higher
- Maven 3.6+ (or use included Maven Wrapper)
- IDE with Java support (IntelliJ IDEA, Eclipse, VS Code)

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Springdependances-main
```

### 2. Build Part 1 (Spring Examples)
```bash
cd part1
./mvnw clean compile
```

### 3. Build Part 2 (Custom Framework)
```bash
cd ../part2/minidi
./mvnw clean compile
```

## 🎮 Running Examples

### Part 1: Spring Examples

#### Static Instantiation
```bash
cd part1
./mvnw exec:java -Dexec.mainClass="com.example.didemo.app.AppStatic"
```

#### Dynamic Instantiation
```bash
./mvnw exec:java -Dexec.mainClass="com.example.didemo.app.AppDynamic"
```

#### Spring XML Configuration
```bash
./mvnw exec:java -Dexec.mainClass="com.example.didemo.springxml.XmlMain"
```

#### Spring Annotations
```bash
./mvnw exec:java -Dexec.mainClass="com.example.didemo.springanno.AnnoMain"
```

### Part 2: Custom Framework

#### XML Configuration
```bash
cd ../part2/minidi
./mvnw exec:java -Dexec.mainClass="com.example.minidi.xml.XmlApplicationContext"
```

#### Annotation Configuration
```bash
./mvnw exec:java -Dexec.mainClass="com.example.minidi.annotations.AnnotationApplicationContext"
```

## 🔍 Key Learning Points

### Dependency Injection Benefits
- **Loose Coupling**: Components depend on interfaces, not implementations
- **Testability**: Easy to mock dependencies for unit testing
- **Flexibility**: Runtime configuration and bean swapping
- **Maintainability**: Centralized dependency management

### Framework Design Patterns
- **Factory Pattern**: Bean instantiation
- **Singleton Pattern**: Bean lifecycle management
- **Strategy Pattern**: Different configuration approaches
- **Template Method**: Common container behavior

### Reflection Usage
- **Dynamic Class Loading**: Runtime class instantiation
- **Method Invocation**: Dynamic method calls
- **Field Access**: Private field modification
- **Annotation Processing**: Runtime annotation discovery

## 🧪 Testing

Run tests for both parts:
```bash
# Part 1 tests
cd part1
./mvnw test

# Part 2 tests
cd ../part2/minidi
./mvnw test
```

## 📚 Project Structure

```
Springdependances-main/
├── part1/                          # Spring Framework examples
│   ├── src/main/java/
│   │   └── com/example/didemo/
│   │       ├── app/               # Different DI approaches
│   │       ├── dao/               # Data access layer
│   │       ├── metier/            # Business logic layer
│   │       ├── springxml/         # Spring XML configuration
│   │       └── springanno/        # Spring annotations
│   └── src/main/resources/
│       ├── applicationContext.xml # Spring XML config
│       └── config.txt             # Dynamic DI config
├── part2/                          # Custom IoC framework
│   └── minidi/
│       ├── src/main/java/
│       │   └── com/example/minidi/
│       │       ├── annotations/   # Custom annotations
│       │       ├── core/          # Framework core
│       │       └── xml/           # XML configuration
│       └── src/main/resources/
│           └── beans.xml          # Custom framework config
└── README.md
```

## 🤝 Contributing

This is an educational project. Feel free to:
- Experiment with different DI patterns
- Extend the custom framework
- Add new configuration approaches
- Improve error handling and validation

## 📖 Further Reading

- [Spring Framework Documentation](https://spring.io/projects/spring-framework)
- [Java Reflection API](https://docs.oracle.com/javase/tutorial/reflect/)
- [Dependency Injection Principles](https://en.wikipedia.org/wiki/Dependency_injection)
- [Inversion of Control](https://en.wikipedia.org/wiki/Inversion_of_control)

## 📄 License

This project is for educational purposes. Feel free to use and modify as needed.

---

**Happy Learning! 🎓**

