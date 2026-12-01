# Week 10 Capstone - Troubleshooting Report

## Issue
GitHub Actions Docker build failed because the Dockerfile referenced an invalid Python base image.

## Error
python:99.99-slim: not found

## Root Cause
The Dockerfile used a non-existent Python Docker image tag:
FROM python:99.99-slim

## Impact
- Docker image build failed.
- Image was not pushed to Amazon ECR.
- GitHub Actions workflow failed.

## Solution
Changed the Dockerfile base image to:
FROM python:3.12-slim

## Verification
Committed and pushed the fix to GitHub.
GitHub Actions completed successfully, and the Docker image was pushed to Amazon ECR.

## Key Learning
Reading CI/CD logs helps identify build failures. Using valid Docker image tags and verifying pipeline execution ensures reliable deployments.
