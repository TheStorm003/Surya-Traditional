# Surya Traditional
![CI](https://github.com/TheStorm003/Surya-Traditional/actions/workflows/ci.yml/badge.svg)

A multi-page website for online pooja services, built with HTML, CSS and JavaScript, using Supabase as the database.

## Pages
Home, About, Services, Location, Order, Register, Login and OTP login (demo).

## Run locally with Docker
    docker build -t surya-traditional:local .
    docker run -d -p 8080:80 --name surya surya-traditional:local
Then open http://localhost:8080

## DevOps work (in progress)
- [x] Docker image served by Nginx
- [x] CI pipeline with GitHub Actions
- [ ] Infrastructure on AWS with Terraform

## Notes
The OTP login is a front-end demo; the OTP is generated in the browser and is not a real authentication system.
