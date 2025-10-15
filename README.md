# 🧾 AWS Textract OCR API — Spring Boot

This service provides a RESTful endpoint that accepts an uploaded image or document (JPEG, PNG, PDF, etc.) and extracts text from it using **AWS Textract**.  
It’s built with **Java 21** and **Spring Boot**, designed for clarity, modularity, and production readiness.

---

## 📁 Project Structure

```
src/main/java/com/example/textract/
├── config/
│   └── AwsConfig.java             # AWS Textract client configuration
├── controller/
│   └── TextractController.java    # REST API controller
├── dto/
│   ├── ExtractTextRequest.java
│   └── ExtractTextResponse.java   # DTOs for API request/response
├── exception/
│   └── TextractException.java     # Custom exception
└── service/
    └── TextractService.java       # Core service for Textract integration
```

---

## ⚙️ Requirements

- **Java 21**
- **Maven 3.9+**
- **AWS Account** with Textract permissions  
  (Required IAM permissions: `textract:DetectDocumentText`)
- **AWS Credentials** configured in your environment:
  ```bash
  export AWS_ACCESS_KEY_ID=yourAccessKey
  export AWS_SECRET_ACCESS_KEY=yourSecretKey
  ```

---

## 🚀 Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-org/aws-textract-springboot.git
cd aws-textract-springboot
```

### 2. Configure Application

`src/main/resources/application.yml`:
```yaml
server:
  port: 8080

aws:
  region: ap-southeast-1  # update to your region
```

Alternatively, use environment variables:
```bash
export AWS_REGION=ap-southeast-1
```

---

## 🧩 Build and Run

### Build
```bash
mvn clean package
```

### Run
```bash
mvn spring-boot:run
```

Once running, the API will be available at:

```
http://localhost:8080/api/v1/textract/extract
```

---

## 📤 API Usage

### Endpoint
`POST /api/v1/textract/extract`

**Content-Type:** `multipart/form-data`

| Parameter | Type | Required | Description |
|------------|------|-----------|--------------|
| `file`     | File | ✅ | Image or PDF to extract text from |

---

### Example (using `curl`)
```bash
curl -X POST http://localhost:8080/api/v1/textract/extract   -F "file=@/path/to/document.png"
```

### Example Response
```json
{
  "lines": [
    "WALMART SUPERCENTER",
    "Thank you for shopping!",
    "Total: $42.89"
  ]
}
```

---

## 🧠 Architecture Overview

| Layer | Responsibility |
|-------|----------------|
| **Controller** | Handles HTTP requests and responses |
| **Service** | Business logic for interacting with AWS Textract |
| **Config** | Centralized AWS SDK client configuration |
| **DTOs** | Defines API boundary objects |
| **Exception** | Centralized error management |

---

## 🧪 Testing

You can test the service using **Postman**, **curl**, or **HTTPie**.

For unit testing, mock `TextractClient` using [Mockito](https://site.mockito.org/):
```java
@ExtendWith(MockitoExtension.class)
class TextractServiceTest {

    @Mock
    private TextractClient textractClient;

    @InjectMocks
    private TextractService textractService;

    @Test
    void shouldExtractTextSuccessfully() throws IOException {
        // Arrange mock response...
    }
}
```

---

## 🧰 Common Issues

| Issue | Cause | Fix |
|-------|--------|-----|
| `AccessDeniedException` | AWS credentials lack Textract permissions | Add `textract:DetectDocumentText` to IAM user/policy |
| `Region not configured` | Missing AWS region | Set via `application.yml` or `AWS_REGION` env var |
| `400 Bad Request` | File param name mismatch | Ensure you send form field name as `file` |

---

## 📦 Future Enhancements

- ✅ Support for **async Textract jobs** (for multi-page PDFs)
- ✅ Integration with **S3 bucket uploads**
- ✅ Add caching and job status tracking
- ✅ Deploy to **AWS ECS or Lambda**

---

## 👨‍💻 Maintainer

**Author:** Alexander Thomas Sayson  
**Role:** Software Engineer (Java / Spring Boot / AWS)
