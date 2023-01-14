## Diagram

The next class diagram describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.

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