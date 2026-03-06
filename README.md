# carolj-cd

Configuration repository for carolj-parent Spring Cloud Config Server.

This repository contains configuration files for the following microservices:
- carolj-cloud-web
- carolj-cloud-gateway
- carolj-cloud-processor

## Structure

Each microservice has its own directory containing:
- `application.yml`: Default configuration
- `application-dev.yml`: Development environment configuration
- `application-sit.yml`: System Integration Testing environment configuration
- `application-prod.yml`: Production environment configuration

## Usage

The Spring Cloud Config Server will serve these configurations based on the application name and active profile.
