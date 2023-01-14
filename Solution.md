## Class diagram

The next class diagram describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.

> **Notation:**
> The diagram was simplified, only showing the necessary for resolve the use case described in the exercise.

```mermaid
classDiagram

ApiURL -- ApiURLv1
ApiURL -- ApiURLv2
ApiURLv1 <|-- ApiURLFactory
ApiURLv2 <|-- ApiURLFactory
ApiURL -- URLParser

class ApiURLv1 {
  parseURL(url: string): object
}

class ApiURLv2 {
  parseURL(url: string): object
}

class ApiURLFactory {
  <<static>>
  createApiURL(apiVersion: string)
}

class ApiURL {
  <<abstract>>
  string apiVersion
  UrlParser urlParser
  iValidateParam queryParamsDefinition
  iValidateParam pathParamsDefinition
  parseURL(url: string): object
}

class URLParser {
  parseURL(url: string)
}

```

## Use case example

* We must receive an url and return the correlative hash depending on url structure

## Scalability

The current solution
