# Contributing

Thank you for your interest in contributing to this project.

## How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-improvement`)
3. Make your changes
4. Test the CloudFormation template with `aws cloudformation validate-template`
5. Commit your changes (`git commit -am 'Add some improvement'`)
6. Push to the branch (`git push origin feature/my-improvement`)
7. Create a Pull Request

## Guidelines

- CloudFormation templates should pass `cfn-lint` validation
- Follow AWS naming conventions for resources
- Update documentation if you change infrastructure behavior
- Include cost impact notes for any new AWS resources
- Test in a non-production account before submitting

## Reporting Issues

Open a GitHub issue with:
- Description of the problem
- Steps to reproduce
- Expected vs actual behavior
- AWS region and account type (standalone vs Organizations)

## Security

If you discover a security vulnerability, please do NOT open an issue. Email the maintainers directly.
