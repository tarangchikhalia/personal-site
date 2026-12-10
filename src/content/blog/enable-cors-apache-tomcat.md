---
title: "How to Enable CORS Origin in Apache Tomcat"
date: 2024-03-02
summary: How to enable CORS in Apache Tomcat by adding a CORS filter to web.xml and restarting the server.
draft: false
---

> Written by human.

## Introduction

Cross-Origin Resource Sharing (CORS) is an important security feature implemented by web browsers to restrict resources (e.g., fonts, JavaScript, etc.) from being requested from another domain outside the domain from which the first resource was served. However, in certain cases, you might need to enable CORS in your Apache Tomcat server to allow cross-origin requests from web applications.

In this blog post, we’ll discuss how to enable CORS in Apache Tomcat to facilitate cross-origin requests.

### Step 1: Modify the `web.xml` File

The first step is to configure a CORS filter in the `web.xml` file of your web application. This filter will handle CORS requests by adding the necessary HTTP headers to allow cross-origin communication. Below is an example of how you can define the CORS filter:

```xml
<filter>
    <filter-name>CorsFilter</filter-name>
    <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
    <init-param>
        <param-name>cors.allowed.origins</param-name>
        <param-value>*</param-value>
    </init-param>
    <init-param>
        <param-name>cors.allowed.methods</param-name>
        <param-value>GET, POST, PUT, DELETE, OPTIONS</param-value>
    </init-param>
    <init-param>
        <param-name>cors.allowed.headers</param-name>
        <param-value>Content-Type, Authorization</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>CorsFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

This filter allows requests from all origins (`*`), specified HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`), and headers (`Content-Type`, `Authorization`). You can customize these parameters based on your application requirements.

**Note: It is not safe to allow all origins (`*`) in production. Restrict the access to only required endpoints.**

### Step 2: Add the CORS Filter Library

If your Tomcat installation does not include the CORS filter library, you need to add it to your project. You can download the JAR file from Maven Central or other repositories and place it in the `WEB-INF/lib` directory of your web application. Here's the Maven dependency for the CORS filter:

```xml
<dependency>
    <groupId>org.apache.tomcat</groupId>
    <artifactId>tomcat-catalina</artifactId>
    <version>your_tomcat_version</version>
</dependency>
```

### Step 3: Restart Tomcat

After making these changes, restart your Apache Tomcat server for the configurations to take effect.

```bash
sudo systemctl restart tomcat
```

### Conclusion

Enabling CORS in Apache Tomcat is crucial for allowing cross-origin requests in web applications. By configuring a CORS filter in the `web.xml` file and adding the necessary CORS filter library, you can ensure that your Tomcat server can handle cross-origin requests securely and efficiently.

Remember to test your web application thoroughly after enabling CORS to ensure that it functions as expected and to mitigate any potential security risks associated with cross-origin communication.
