# OpenAPI

The server offers an OpenAPI specification.
To see the current version, open `http://localhost:<CURRENT_APP_PORT>/openapi.json`.
To see the **Swagger** page, open `http://localhost:<CURRENT_APP_PORT>/docs#/`.

### Frontend schema generation

1. Run this command ```npx openapi-zod-client http://localhost:<CURRENT_APP_PORT>/openapi.json -o ./src/ui/api/generated-schemas.ts``` or use following ```package.json``` script ```generate:api:schema``` (hard-coded default port ```41050```) to generate schema ```.ts``` file.