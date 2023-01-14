# Class diagram

The next class diagram describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.

> **Notation:**
> The diagram was simplified, and only shows the necessary to resolve the use case described in the exercise.

```mermaid
classDiagram

ApiURLv1 <|-- ApiURLFactory
ApiURLv2 <|-- ApiURLFactory
ApiURL -- URLParser
ApiURL -- ApiURLv1
ApiURL -- ApiURLv2


class ApiURLv1 {
  parseURL(url: string): object
}

class ApiURLv2 {
  parseURL(url: string): object
}

class ApiURLFactory {
  static createApiURL(apiVersion: string)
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

# Use case example

* We must receive an URL and return the correlative hash depending on URL structure.

**Entry URL **

`'/6/api/listings/3?sort=desc&limit=10'`

**Expect result HASH**

```json
{
version: 6,
collection: 'listings',
id: 3,
sort: 'desc',
limit: 10
}
```

1. Create a new instance of ApiURL using the ApiURL Factory

```javascript
const apiURL = ApiURLFactory.createApiURL('v1');
```

2. Use the ApiURL instance and call the `parseURL` method.

```javascript
const urlHash = apiURLv1.parseURL("http://example.com/6/api/listings/3?sort=desc&limit=10");
```

3. The `parseURL` method will return an object with the URL details hashed. For this case the result is:

```json
{
version: 6,
collection: 'listings',
id: 3,
sort: 'desc',
limit: 10
}
```

You can check all the possibilities in the apiURLv1 test [file](https://github.com/Machi3mfl/url-parser-exercise/blob/ba9ee0c8712ea37fb3cd4b8667869948c36d4815/src/models/ApiURL/v1/apiURLv1.test.ts)

# Scalability

The current solution is adaptable if the URL structure change. For example, if the path changes and now we have more parts separated by "/".
All we must do is create a new class derived from ApiURL abstract class and add the validation parts defined in the `pathParamsDefinition` and  `queryParamsDefinition`.
These variables take care of parts validations and must implement the `iValidateParam interface`

```javascript
interface iValidateParam {
  [key: string]: (value: string) => iValidateParamResponse
}

interface iValidateParamResponse {
   error: string | false; 
   value?: any ;
}
```

You can check the logic used in the apiURl version 1 for more details.

### URL paths Definition

```javascript
pathParamsDefinition: iValidateParam = {
    version: (value: string) => {
      if (!isPositiveFloat(value)) {
        return {
          error: `Error: value "${value}" for "version" url param is invalid`,
          value,
        };
      }
      return { error: false, value };
    },
    api: (value: string) => {
      if (value !== "api") {
        return {
          error: `Error: value "${value}" for "api" url param is invalid`,
          value,
        };
      }
      return { error: false };
    },
    collection: (value: string) => {
      return { error: false, value };
    },
    id: (value: string) => {
      if (!isPositiveInteger(value)) {
        return {
          error: `Error: value "${value}" for "id" url param is invalid`,
          value,
        };
      }
      return { error: false, value: parseInt(value) };
    },
  };
```

### URL Query Params Definition

```javascript
queryParamsDefinition: iValidateParam = {
    sort: (value: string) => {
      if (!["DESC", "ASC"].includes(value.toUpperCase())) {
        return {
          error: `Error: value "${value}" for "sort" search param is invalid`,
          value: value,
        };
      }
      return { error: false, value: value };
    },
    limit: (value: string) => {
      if (!isPositiveInteger(value)) {
        return {
          error: `Error: value "${value}" for "limit" search param is invalid`,
          value,
        };
      }
      return { error: false, value: parseInt(value) };
    },
  };
```

In this way, we can easily use the URL parser for every URL structure. 