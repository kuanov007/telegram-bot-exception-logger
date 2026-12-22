# Telegram Error Notifier

A Spring Boot starter that automatically captures unhandled exceptions and sends detailed reports to Telegram in real-time.

**Stack:** Spring Boot 3.x · Java 17+ · WebClient · Telegram Bot API 

## Key Features

- Zero configuration (plug and play)
- Automatic global exception capture
- Full HTTP request context (endpoint, IP, user, body)
- Asynchronous Telegram notifications

## Installation

```xml
<repositories>
  <repository>
    <id>github</id>
    <url>[https://maven.pkg.github.com/kuanov007/telegram-error-notifier](https://maven.pkg.github.com/kuanov007/telegram-error-notifier)</url>
  </repository>
</repositories>

<dependency>
  <groupId>io.github.azamat</groupId>
  <artifactId>telegram-error-notifier</artifactId>
  <version>1.0.0</version>
</dependency>
