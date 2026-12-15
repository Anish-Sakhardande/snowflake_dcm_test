# snowflake_dcm_test

## Snowflake CI/CD

The `Snowflake CI/CD` workflow checks SQL whitespace and empty changed SQL files on pull requests. To deploy, manually run the workflow from the `main` branch and provide a repository-relative `.sql` file. The default `hello.sql` is a sample query; select a deployment script to apply actual changes.

The deployment uses these Snowflake settings:

- Account: `RO85437`
- User: `GITHUB_DEPLOY_SVC`
- Role: `TEST_DB_DEPLOYER`

Configure a GitHub Environment named `production`. Set required reviewers on it if deployments need an approval gate. In Snowflake, configure the service user to trust this GitHub OIDC subject:

```sql
CREATE USER GITHUB_DEPLOY_SVC
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = OIDC
    ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = 'repo:Anish-Sakhardande/snowflake_dcm_test:environment:production'
  );
```

Grant `TEST_DB_DEPLOYER` to the service user with only the privileges needed by the selected SQL deployment. No password, private key, or long-lived Snowflake token is stored in GitHub.