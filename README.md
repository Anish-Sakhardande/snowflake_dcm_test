# snowflake_dcm_test

## Snowflake CI/CD

The `Snowflake CI/CD` workflow checks SQL whitespace and empty changed SQL files on pull requests. To deploy, manually run the workflow from the `main` branch and provide a repository-relative `.sql` file. The default `hello.sql` is a sample query; select a deployment script to apply actual changes.

Configure a GitHub Environment named `production` and add these environment variables:

- `SNOWFLAKE_ACCOUNT`: Snowflake account identifier
- `SNOWFLAKE_USER`: Snowflake service user configured for GitHub OIDC
- `SNOWFLAKE_ROLE`: least-privilege role granted to that service user

Set required reviewers on the `production` environment if deployments need an approval gate. In Snowflake, configure the service user to trust this GitHub OIDC subject:

```sql
CREATE USER <service_user>
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = OIDC
    ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = 'repo:Anish-Sakhardande/snowflake_dcm_test:environment:production'
  );
```

Grant the service user only the privileges needed by the selected SQL deployment. No password, private key, or long-lived Snowflake token is stored in GitHub.