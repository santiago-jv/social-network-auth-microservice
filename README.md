# Social network authentication API

NestJS backend for users, authentication and posts. The authentication controller exposes `POST /api/v1/auth/register` and `POST /api/v1/auth/login`. The posts controller handles `GET /v1/posts`.

## Local development

Review the AWS Secrets Manager adapter, JWT key loading and PostgreSQL settings in `src/app.module.ts` before starting. Use development credentials and an isolated database because TypeORM synchronizes the schema. The default port is 3000. The deployment workflow targets Elastic Beanstalk on pull requests.

```sh
npm ci
npm run start:dev
```

Run `npm run build` to check the production build locally.
