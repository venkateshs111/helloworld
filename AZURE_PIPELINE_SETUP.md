# Azure Pipeline - Local Setup Guide

This repository is configured with Azure Pipelines for CI/CD. You can run the pipeline locally on your laptop or connect it to Azure DevOps for cloud-based execution.

## Prerequisites

### For Local Execution

1. **Java Development Kit (JDK) 8**
   ```
   java -version
   ```
   Download from: https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html

2. **Maven 3.6+**
   ```
   mvn --version
   ```
   Download from: https://maven.apache.org/download.cgi

3. **Docker** (Optional, for Docker image building)
   ```
   docker --version
   ```
   Download from: https://www.docker.com/products/docker-desktop

4. **Azure CLI** (Optional, for Azure DevOps integration)
   ```
   az --version
   ```
   Download from: https://docs.microsoft.com/cli/azure

## File Structure

```
├── azure-pipelines.yml                # Main pipeline definition
├── .azure-pipelines/
│   └── release.yml                   # Release pipeline definition
└── AZURE_PIPELINE_SETUP.md           # This file
```

## Local Execution

### 1. Build and Test Locally

```bash
# Clean build
mvn clean install

# Run tests
mvn test

# Build without tests
mvn clean package -DskipTests
```

### 2. Run the Application

**Option A: Direct JAR Execution**
```bash
java -jar target/helloworld-0.0.1-SNAPSHOT.jar
```

**Option B: Maven Spring Boot Plugin**
```bash
mvn spring-boot:run
```

**Option C: Docker**
```bash
# Build Docker image
docker build -t helloworld:latest .

# Run container
docker run -p 8080:8080 helloworld:latest
```

### 3. Access the Application

Once running, visit:
- Home Page: http://localhost:8080/
- Health Check: http://localhost:8080/health
- Metrics: http://localhost:8080/metrics

## Azure DevOps Integration

### Setup Instructions

1. **Create Azure DevOps Project**
   - Go to https://dev.azure.com
   - Create a new project

2. **Connect Repository**
   ```bash
   git remote add azure <your-azure-devops-repo-url>
   git push -u azure master
   ```

3. **Create Pipeline**
   - In Azure DevOps, go to Pipelines > Create Pipeline
   - Select your repository
   - Choose "Existing Azure Pipelines YAML file"
   - Select `azure-pipelines.yml`
   - Save and Queue

4. **Configure Release Pipeline**
   - Go to Pipelines > Releases
   - Create New Release Pipeline
   - Add artifacts from build pipeline
   - Add stages and configure deployment

## Pipeline Stages

### Build Stage
- Installs Java 8
- Runs `mvn clean install`
- Executes unit and integration tests
- Publishes test results
- Publishes code coverage

### Package Stage
- Builds Docker image from Dockerfile
- Tags image with build ID

### Release Stage
- Displays deployment instructions
- Ready for deployment to target environment

## Variables

You can customize the pipeline by modifying variables in `azure-pipelines.yml`:

```yaml
variables:
  buildConfiguration: 'Release'
  artifactName: 'helloworld-app'
```

## Troubleshooting

### Maven Build Fails
- Ensure Java 8 is installed and JAVA_HOME is set
- Clear Maven cache: `mvn clean`
- Update Maven: `mvn -U clean install`

### Docker Build Fails
- Ensure Docker is running
- Check Dockerfile syntax
- Verify Maven artifacts exist before Docker build

### Tests Fail
- Run tests locally: `mvn test`
- Check test output in `target/surefire-reports/`
- Review test files in `src/test/java/`

## Additional Resources

- [Azure Pipelines Documentation](https://docs.microsoft.com/azure/devops/pipelines)
- [Maven Documentation](https://maven.apache.org/guides/)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Docker Documentation](https://docs.docker.com/)

## Next Steps

1. Commit and push pipeline files to your repository
2. Set up Azure DevOps project (if using cloud)
3. Configure pipeline secrets and variables
4. Queue first build and monitor results
5. Set up automated triggers for your branches
