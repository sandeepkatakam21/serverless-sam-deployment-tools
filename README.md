# serverless-sam-deployment-tools

Tools and scripts to automate AWS SAM deployments, fix Globals/config errors, and handle API Gateway method conflicts.

## Overview
This repo provides CLI tools, GitHub Actions, and sample templates that harden and automate AWS Serverless Application Model (SAM) deployments. It focuses on common pitfalls: Globals formatting, configuration overrides, and duplicate API Gateway method/path conflicts during transform/deploy.

## Features
- One-command validate and deploy workflow (sam validate -> sam build -> sam deploy)
- Auto-fix for common Globals formatting issues (YAML indentation, property placement)
- Detector for conflicting AWS::Serverless::Api methods (duplicate path+method)
- Linter for parameters/mappings/conditions that drift between stacks and envs
- GitHub Actions workflows for PR checks and protected main deployments

## Quickstart
1. Install SAM CLI and AWS CLI.
2. Clone and run: `./tools/sam-smart-deploy.sh -t template.yaml -s my-stack -r ap-south-1`.
3. Use `.github/workflows/sam-ci.yml` for PR validation and `.github/workflows/sam-deploy.yml` for main.

## Sample Fixes
- Globals Changes: ensure top-level `Globals` contains `Function`, `Api` blocks; move timeouts/memory policies there to remove duplication.
- Duplicate Method Errors: detect and dedupe conflicting `Events` with same `Path` and `Method` under different functions; script outputs a report and suggested merges.

## Troubleshooting
- Template transform errors: run `./tools/sam-lint.py --template template.yaml` to pinpoint offending resource.
- API Gateway conflicts: run `./tools/apigw-conflict-check.py` to list duplicates and suggested fixes.
- Deploy rollbacks: enable `--fail-on-change-empty-changeset` and review drift via `./tools/cfn-drift-check.sh`.

## References
- AWS SAM Docs: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html
- CloudFormation Linter: https://github.com/aws-cloudformation/cfn-lint
- Common duplicate method error: https://repost.aws/knowledge-center/api-gateway-conflicting-method

## Contributing
PRs welcome. Please open issues with the failing template snippet and error logs.

## License
Apache-2.0 (proposed).
