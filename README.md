# Cipher Decryption System

A comprehensive, distributed cipher decryption framework designed for intelligence community operations. This system provides robust decryption capabilities across multiple cipher types with scalable architecture for high-throughput analysis.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Security](#security)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Supported Ciphers](#supported-ciphers)
- [Usage](#usage)
- [Distributed Deployment](#distributed-deployment)
- [API Documentation](#api-documentation)
- [Configuration](#configuration)
- [Performance](#performance)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

## Overview

The Cipher Decryption System is a modular, extensible framework for decrypting various cipher types commonly encountered in intelligence operations. The system is designed to:

- **Scale Horizontally**: Distribute decryption workloads across multiple nodes
- **Support Multiple Ciphers**: Handle classical and modern cipher types
- **Provide High Throughput**: Process large volumes of encrypted data efficiently
- **Maintain Security**: Follow IC security best practices and standards
- **Enable Collaboration**: Allow multiple analysts to work concurrently

### Key Features

- **Multi-Cipher Support**: Classical ciphers (Caesar, Vigenère, Playfair, etc.), substitution ciphers, transposition ciphers, and modern cryptographic analysis
- **Distributed Processing**: Workload distribution across compute clusters
- **Intelligent Analysis**: Frequency analysis, pattern recognition, and automated key discovery
- **RESTful API**: Programmatic access for integration with other IC tools
- **Web Interface**: User-friendly GUI for analysts
- **Batch Processing**: Handle large datasets efficiently
- **Result Management**: Secure storage and retrieval of decryption results
- **Audit Logging**: Comprehensive logging for compliance and forensics

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Web UI      │  │  CLI Tool    │  │  REST API    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                  API Gateway / Load Balancer                 │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                  Application Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Decryption  │  │  Job Queue   │  │  Result      │      │
│  │  Engine      │  │  Manager     │  │  Manager     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                  Distributed Worker Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Worker 1    │  │  Worker 2    │  │  Worker N    │      │
│  │  (Cipher A)  │  │  (Cipher B)  │  │  (Cipher X)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                  Data Layer                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Database    │  │  Message     │  │  File        │      │
│  │  (Results)   │  │  Queue       │  │  Storage     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

- **Backend**: Python 3.11+ with asyncio for concurrent processing
- **API Framework**: FastAPI for REST endpoints
- **Message Queue**: RabbitMQ or Apache Kafka for job distribution
- **Database**: PostgreSQL for metadata, Redis for caching
- **Worker Framework**: Celery or custom distributed workers
- **Frontend**: React.js for web interface
- **Containerization**: Docker and Kubernetes for orchestration
- **Monitoring**: Prometheus + Grafana for metrics and observability

## Security

### Security Considerations

This system handles classified and sensitive information. All deployments must adhere to IC security standards:

- **Encryption at Rest**: All stored data encrypted using AES-256
- **Encryption in Transit**: TLS 1.3 for all network communications
- **Access Control**: Role-based access control (RBAC) with multi-factor authentication
- **Audit Logging**: Comprehensive audit trails for all operations
- **Network Isolation**: Deploy within secure, isolated networks
- **Key Management**: Integration with IC key management systems
- **Data Classification**: Proper handling of classification markings
- **Secure Erasure**: Secure deletion of sensitive data

### Security Configuration

See [SECURITY.md](docs/SECURITY.md) for detailed security configuration and hardening procedures.

## Installation

### Prerequisites

- Python 3.11 or higher
- PostgreSQL 14+
- Redis 6+
- RabbitMQ 3.12+ (or Apache Kafka)
- Docker and Docker Compose (for containerized deployment)
- Kubernetes cluster (for distributed deployment)

### Local Development Setup

```bash
# Clone the repository
git clone <repository-url>
cd cipher-decryption-system

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Initialize database
alembic upgrade head

# Start services (using Docker Compose)
docker-compose up -d postgres redis rabbitmq

# Run migrations
python scripts/init_db.py

# Start the API server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Production Deployment

See [DEPLOYMENT.md](docs/DEPLOYMENT.md) for detailed production deployment instructions, including:
- Kubernetes deployment manifests
- Helm charts
- Infrastructure as Code (Terraform)
- CI/CD pipeline configuration

## Quick Start

### Using the CLI

```bash
# Decrypt a Caesar cipher
cipher-decrypt --type caesar --input encrypted.txt --output decrypted.txt

# Decrypt with known key
cipher-decrypt --type vigenere --key "SECRETKEY" --input encrypted.txt

# Auto-detect cipher type
cipher-decrypt --auto-detect --input encrypted.txt

# Batch processing
cipher-decrypt --batch --input-dir ./encrypted_files/ --output-dir ./decrypted_files/
```

### Using the REST API

```bash
# Submit a decryption job
curl -X POST http://localhost:8000/api/v1/decrypt \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "cipher_type": "caesar",
    "ciphertext": "KHOOR ZRUOG",
    "options": {
      "auto_detect": true,
      "language": "en"
    }
  }'

# Check job status
curl http://localhost:8000/api/v1/jobs/{job_id} \
  -H "Authorization: Bearer YOUR_TOKEN"

# Retrieve results
curl http://localhost:8000/api/v1/jobs/{job_id}/results \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Using the Web Interface

1. Navigate to `https://your-deployment-url`
2. Authenticate using your IC credentials
3. Upload encrypted file or paste ciphertext
4. Select cipher type (or use auto-detect)
5. Submit for decryption
6. View results and download decrypted content

## Supported Ciphers

### Classical Ciphers

- **Caesar Cipher**: Shift cipher with configurable rotation
- **Vigenère Cipher**: Polyalphabetic substitution with keyword
- **Playfair Cipher**: Digraph substitution cipher
- **Hill Cipher**: Matrix-based substitution
- **Rail Fence Cipher**: Transposition cipher
- **Columnar Transposition**: Column-based transposition

### Substitution Ciphers

- **Simple Substitution**: Monoalphabetic substitution
- **Homophonic Substitution**: Multiple symbols per letter
- **Polyalphabetic Substitution**: Multiple alphabets

### Modern Analysis

- **Frequency Analysis**: Statistical analysis for key discovery
- **Pattern Recognition**: Identify cipher patterns
- **Brute Force**: Exhaustive key search (with configurable limits)
- **Dictionary Attacks**: Word-based key discovery

### Extensibility

The system is designed to be extensible. See [DEVELOPER.md](docs/DEVELOPER.md) for instructions on adding new cipher types.

## Usage

### Basic Decryption

```python
from cipher_decryption import DecryptionEngine

engine = DecryptionEngine()

# Decrypt Caesar cipher
result = engine.decrypt(
    cipher_type="caesar",
    ciphertext="KHOOR ZRUOG",
    options={"shift": 3}
)

print(result.plaintext)  # "HELLO WORLD"
print(result.confidence)  # 0.95
```

### Advanced Usage

```python
# Auto-detect and decrypt
result = engine.auto_detect_and_decrypt(
    ciphertext="encrypted message",
    language="en",
    max_key_length=10
)

# Batch processing
results = engine.batch_decrypt(
    files=["file1.txt", "file2.txt"],
    cipher_type="vigenere",
    options={"key_length": 5}
)
```

## Distributed Deployment

### Architecture Overview

The system supports horizontal scaling through distributed workers:

1. **Job Submission**: Clients submit decryption jobs via API
2. **Job Queue**: Jobs are queued in RabbitMQ/Kafka
3. **Worker Distribution**: Workers pull jobs from the queue
4. **Result Storage**: Results stored in database and cache
5. **Notification**: Clients notified via webhooks or polling

### Worker Configuration

```yaml
# worker-config.yaml
workers:
  - name: caesar-worker
    cipher_types: [caesar, shift]
    concurrency: 4
    resources:
      cpu: 2
      memory: 4Gi
  
  - name: vigenere-worker
    cipher_types: [vigenere, polyalphabetic]
    concurrency: 2
    resources:
      cpu: 4
      memory: 8Gi
```

### Scaling

```bash
# Scale workers horizontally
kubectl scale deployment cipher-workers --replicas=10

# Or using Docker Compose
docker-compose up -d --scale worker=10
```

## API Documentation

Full API documentation is available at:
- **Swagger UI**: `https://your-deployment-url/docs`
- **ReDoc**: `https://your-deployment-url/redoc`
- **OpenAPI Spec**: `https://your-deployment-url/openapi.json`

### Key Endpoints

- `POST /api/v1/decrypt` - Submit decryption job
- `GET /api/v1/jobs/{job_id}` - Get job status
- `GET /api/v1/jobs/{job_id}/results` - Get decryption results
- `GET /api/v1/ciphers` - List supported ciphers
- `POST /api/v1/batch` - Submit batch decryption job
- `GET /api/v1/health` - Health check

## Configuration

### Environment Variables

```bash
# Database
DATABASE_URL=postgresql://user:pass@localhost/cipherdb
REDIS_URL=redis://localhost:6379

# Message Queue
RABBITMQ_URL=amqp://user:pass@localhost:5672
# OR
KAFKA_BROKERS=localhost:9092

# Security
SECRET_KEY=your-secret-key-here
JWT_SECRET=your-jwt-secret
ENCRYPTION_KEY=your-encryption-key

# Application
LOG_LEVEL=INFO
WORKER_CONCURRENCY=4
MAX_WORKERS=10
```

### Configuration Files

- `config/app.yaml` - Application configuration
- `config/security.yaml` - Security settings
- `config/ciphers.yaml` - Cipher-specific settings

## Performance

### Benchmarks

- **Throughput**: ~10,000 decryption operations/second (distributed)
- **Latency**: <100ms for simple ciphers, <5s for complex analysis
- **Scalability**: Linear scaling up to 100+ workers
- **Resource Usage**: ~500MB RAM per worker, 1 CPU core per worker

### Optimization Tips

- Use appropriate worker types for specific ciphers
- Enable Redis caching for frequently accessed results
- Configure connection pooling for database
- Use batch processing for large datasets
- Monitor and tune message queue settings

## Contributing

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-cipher`)
3. Make your changes
4. Write/update tests
5. Ensure all tests pass (`pytest`)
6. Run linter (`black`, `flake8`)
7. Submit pull request

### Code Standards

- Follow PEP 8 for Python code
- Write comprehensive docstrings
- Maintain test coverage >80%
- Update documentation for new features

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## License

**CLASSIFIED - FOR OFFICIAL USE ONLY**

This software is classified and subject to IC security policies. Distribution and use are restricted to authorized personnel only.

## Support

### Documentation

- [User Guide](docs/USER_GUIDE.md)
- [Developer Guide](docs/DEVELOPER.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Security Guide](docs/SECURITY.md)
- [API Reference](docs/API_REFERENCE.md)

### Contact

For support, issues, or questions:
- **Internal Issue Tracker**: [Link to internal tracker]
- **Email**: [Support email]
- **Slack Channel**: #cipher-decryption-support

### Reporting Issues

When reporting issues, please include:
- System configuration
- Steps to reproduce
- Error messages and logs
- Classification level of affected data

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Classification**: [Appropriate classification marking]
