# Validator Node

Validate incoming data with comprehensive validation rules including required fields, data types, email, URL, min/max length, regex patterns, and custom validation logic.

## Features

- ✅ Required field validation
- ✅ Data type validation (string, number, boolean, array, object)
- ✅ Email and URL validation
- ✅ Min/Max length and value validation
- ✅ Regex pattern matching
- ✅ Enum/options validation
- ✅ Custom validation functions
- ✅ Nested field support
- ✅ Dual outputs (valid/invalid)
- ✅ Multiple error collection

## Use Cases

1. **API Input Validation** - Validate request body before processing
2. **Form Validation** - Check user input from forms
3. **Data Quality Checks** - Ensure data meets requirements
4. **Security Validation** - Validate authentication tokens, API keys
5. **Business Rules** - Apply custom business logic validation

## Outputs

The Validator node has **two outputs**:
1. **Valid Output** (top) - Data that passed all validation rules
2. **Invalid Output** (bottom) - Data that failed validation with error details

## Validation Rules

Rules are defined as a JSON array. Each rule object can have:

```json
{
  "field": "email",           // Field name (supports nested: "user.email")
  "type": "email",            // Data type or format
  "required": true,           // Is field required?
  "min": 5,                   // Minimum length/value
  "max": 100,                 // Maximum length/value
  "pattern": "^[A-Z]",        // Regex pattern
  "options": ["a", "b"],      // Allowed values (enum)
  "message": "Custom error",  // Custom error message
  "custom": "return value > 0" // Custom validation function
}
```

## Supported Types

### Basic Types
- `string` - Text value
- `number` - Numeric value (int or float)
- `integer` - Whole number only
- `boolean` - true/false
- `array` - Array/list
- `object` - Object/dictionary

### Format Types
- `email` - Valid email address
- `url` - Valid URL
- `date` - Valid date
- `uuid` - Valid UUID
- `phone` - Phone number format
- `alphanumeric` - Letters and numbers only

## Configuration

### Validation Rules
Define rules as JSON array. Each rule validates one field.

### Stop on First Error
- `true`: Stop validation after first error (faster)
- `false`: Collect all validation errors (default)

### Include Valid Data in Error Output
- `true`: Include original data in error output (default)
- `false`: Only return error information

## Example Rules

### 1. Required Email
```json
[
  {
    "field": "email",
    "type": "email",
    "required": true,
    "message": "Valid email address is required"
  }
]
```

### 2. String Length
```json
[
  {
    "field": "username",
    "type": "string",
    "required": true,
    "min": 3,
    "max": 20,
    "message": "Username must be 3-20 characters"
  }
]
```

### 3. Number Range
```json
[
  {
    "field": "age",
    "type": "integer",
    "required": true,
    "min": 18,
    "max": 120,
    "message": "Age must be between 18 and 120"
  }
]
```

### 4. Enum/Options
```json
[
  {
    "field": "status",
    "type": "string",
    "required": true,
    "options": ["active", "inactive", "pending"],
    "message": "Status must be active, inactive, or pending"
  }
]
```

### 5. Regex Pattern
```json
[
  {
    "field": "zipCode",
    "type": "string",
    "pattern": "^\\d{5}(-\\d{4})?$",
    "message": "Invalid ZIP code format"
  }
]
```

### 6. Multiple Fields
```json
[
  {
    "field": "email",
    "type": "email",
    "required": true
  },
  {
    "field": "password",
    "type": "string",
    "required": true,
    "min": 8,
    "message": "Password must be at least 8 characters"
  },
  {
    "field": "age",
    "type": "integer",
    "min": 18
  }
]
```

### 7. Nested Fields
```json
[
  {
    "field": "user.email",
    "type": "email",
    "required": true
  },
  {
    "field": "user.profile.age",
    "type": "integer",
    "min": 18
  }
]
```

### 8. Custom Validation
```json
[
  {
    "field": "price",
    "type": "number",
    "custom": "return value > 0 && value < 10000",
    "message": "Price must be between 0 and 10000"
  }
]
```

## Example Workflows

### 1. User Registration Validation
```
Webhook Trigger → Request Parser → Validator → MySQL Insert → HTTP Response
                                        ↓ (invalid)
                                   HTTP Response (400 error)
```

Validation Rules:
```json
[
  {
    "field": "email",
    "type": "email",
    "required": true,
    "message": "Valid email is required"
  },
  {
    "field": "password",
    "type": "string",
    "required": true,
    "min": 8,
    "message": "Password must be at least 8 characters"
  },
  {
    "field": "age",
    "type": "integer",
    "required": true,
    "min": 18,
    "message": "Must be 18 or older"
  }
]
```

### 2. Product Creation
```
Webhook → Parser → Validator → MySQL → Response
                       ↓
                   Error Response
```

Rules:
```json
[
  {
    "field": "name",
    "type": "string",
    "required": true,
    "min": 3,
    "max": 100
  },
  {
    "field": "price",
    "type": "number",
    "required": true,
    "min": 0.01
  },
  {
    "field": "category",
    "type": "string",
    "required": true,
    "options": ["electronics", "clothing", "food", "books"]
  }
]
```

### 3. Update Profile
```
Webhook → Parser → Validator → MySQL Update → Response
                       ↓
                   Error Response
```

Rules:
```json
[
  {
    "field": "username",
    "type": "string",
    "min": 3,
    "max": 20,
    "pattern": "^[a-zA-Z0-9_]+$",
    "message": "Username can only contain letters, numbers, and underscores"
  },
  {
    "field": "website",
    "type": "url",
    "required": false
  },
  {
    "field": "bio",
    "type": "string",
    "max": 500
  }
]
```

## Error Output Format

When validation fails, the invalid output contains:

```json
{
  "valid": false,
  "errors": [
    {
      "field": "email",
      "rule": "email",
      "message": "Valid email is required"
    },
    {
      "field": "age",
      "rule": "min",
      "message": "age must be at least 18"
    }
  ],
  "data": {
    "email": "invalid-email",
    "age": 15
  }
}
```

## Best Practices

1. **Validate early** - Place validator right after request parser
2. **Use specific error messages** - Help users understand what's wrong
3. **Validate required fields first** - Use `stopOnFirstError` for performance
4. **Use appropriate types** - Choose the most specific type (email vs string)
5. **Handle invalid output** - Always connect invalid output to error response
6. **Don't over-validate** - Only validate what's necessary
7. **Use nested fields** - Validate complex objects with dot notation

## Tips

- Connect valid output to your main workflow
- Connect invalid output to HTTP Response with 400 status code
- Use `stopOnFirstError: true` for better performance when you only need to know if data is valid
- Combine multiple rules for comprehensive validation
- Use custom validation for complex business logic
- Test validation rules with various inputs
- Regex patterns must be valid JavaScript regex

## Common Validation Patterns

**Email**: Built-in `email` type  
**Password**: `min: 8`, `pattern` for complexity  
**Username**: `alphanumeric` type, `min/max` length  
**Phone**: `phone` type or custom pattern  
**URL**: Built-in `url` type  
**Date**: Built-in `date` type  
**Enum**: Use `options` array  
**Positive Number**: `type: "number"`, `min: 0`
