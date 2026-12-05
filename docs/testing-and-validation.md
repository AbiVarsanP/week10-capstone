

\# Testing and Validation Report



\## 1. Application Testing



The Flask application was tested using Python unittest.



| Test | Result |

|---|---|

| Home endpoint (/) | Passed |

| Health endpoint (/health) | Passed |

| Readiness endpoint (/ready) | Passed |



\*\*Local test command:\*\*



```bash

python -m unittest discover -s tests -v

```



Result: 3 tests passed.



\## 2. Docker Container Testing



Tested Docker image `week10-capstone:v1.1` and verified:



\- Container started successfully.

\- Docker health status changed to healthy.

\- All three application endpoints returned expected responses.

\- Application ran as non-root user `appuser`.



\## 3. Failure and Recovery Testing



Simulated application unavailability by stopping the container.



| Test | Result |

|---|---|

| Stop container | Successful |

| Health endpoint while stopped | Connection failed as expected |

| Restart container | Successful |

| Health check after restart | Healthy |

| Health-check failing streak | 0 |



Docker health-check history recorded four successful checks after recovery.



\## 4. Resource Monitoring



Measured using `docker stats` during an idle test.



| Metric | Observed value |

|---|---:|

| CPU usage | 0.02% |

| Memory usage | 25.12 MiB |

| Memory utilization | 0.32% |

| Running processes | 1 |



These are observed idle-state measurements, not load-test results.



\## 5. Docker Image Optimization



Improved `.dockerignore` to exclude unnecessary development files, Terraform configuration, tests and documentation.



Built a new image:



`week10-capstone:v1.2`



| Measurement | Result |

|---|---:|

| Build duration | 1.8 seconds |

| Docker build context | 591 bytes |

| Image disk usage | 198 MB |

| Image content size | 48.3 MB |



The image size remained unchanged because the excluded files were not copied into the image by the Dockerfile.



\## 6. Optimized Image Verification



Verified image `v1.2`:



\- Container started successfully.

\- Docker health status: healthy.

\- Home, health and readiness endpoints passed.

\- Container ran as `appuser`.



\## 7. CI/CD Pipeline Testing



Updated GitHub Actions to install Python dependencies and run Flask tests before AWS authentication and ECR publishing.



Verification:

\- Automated tests passed.

\- AWS authentication through OIDC succeeded.

\- Amazon ECR login succeeded.

\- Docker image build and push succeeded.



GitHub Actions run ID: `47548584591`.



\## 8. Limitations



\- Docker resource measurements were taken under idle conditions.

\- No load or stress testing was performed.

\- The v1.2 image was built and tested locally; it was not pushed to ECR.

\- The CI/CD workflow publishes images to ECR but does not automatically redeploy an already-running EC2 container.



\## Conclusion



Application testing, Docker health monitoring, failure recovery, container security, resource inspection, build-context optimization and CI/CD integration were verified successfully.



