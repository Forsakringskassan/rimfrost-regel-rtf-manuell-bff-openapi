# OpenAPI-specifikation för RTF manuell BFF

Beskriver API:t mellan `rimfrost-regel-rtf-manuell-fe` och `rimfrost-regel-rtf-manuell-bff`. `openapi.yaml`
är kontraktet: både BFF:ens Java-interface och FE:ns TypeScript-typer genereras från den, så de
två kan inte glida isär utan att något bygge blir rött.

## Ändra API:t

1. Ändra `openapi.yaml` i en PR.
2. Efter merge: kör workflowen **Bundle API Release**. Den skapar en tagg (t.ex. `0.2.0`),
   publicerar Maven-artefakterna och lägger npm-paketet på GitHub Releasen. Om jobbet
   `npm-release-asset` fallerar: kör om det misslyckade jobbet.
3. Uppdatera versionen i BFF:en och FE:n. Bygget blir rött där koden inte stämmer med den nya
   specen. Rätta i samma PR.

## BFF (Java)

```xml
<dependency>
  <groupId>se.fk.rimfrost.regel.rtf.manuell.bff</groupId>
  <artifactId>rimfrost-regel-rtf-manuell-bff-openapi-jaxrs-spec</artifactId>
  <version>0.2.0</version>
</dependency>
```

Controllern implementerar det genererade interfacet och returnerar de genererade modellerna. Se
`RtfManuellBffController` i `rimfrost-regel-rtf-manuell-bff` för ett exempel.

## FE (TypeScript)

Varje release har npm-paketet `@forsakringskassan/rimfrost-regel-rtf-manuell-bff-openapi` som fil
på GitHub Releasen, bredvid `maven-staging.tar.gz`. FE:n installerar paketet från releasens URL,
utan token, och genererar typerna med `openapi-typescript` från specen i paketet.

1. Installera paketet och `openapi-typescript`:

   ```sh
   npm install -D https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-bff-openapi/releases/download/0.2.0/forsakringskassan-rimfrost-regel-rtf-manuell-bff-openapi-0.2.0.tgz
   npm install -D openapi-typescript
   ```

2. I `package.json`:

   ```json
   "generate:api": "openapi-typescript node_modules/@forsakringskassan/rimfrost-regel-rtf-manuell-bff-openapi/dist/openapi.yaml -o src/generated/bff.d.ts",
   "dev": "npm run generate:api && vite",
   "build": "npm run generate:api && vue-tsc -b && vite build"
   ```

3. Lägg `src/generated/` i `.gitignore`.
4. Exportera typerna med läsbara namn i `src/types.ts`:

   ```ts
   import type { components } from "./generated/bff";

   export type GetTaskResponse = components["schemas"]["GetTaskResponse"];
   ```

5. Ny version: byt versionen på båda ställena i URL:en i `package.json` och kör `npm install`,
   så att `package-lock.json` följer med.
6. Se till att FE-repot har en PR-workflow som kör `npm run build`. Annars blir en PR som bryter
   typerna aldrig röd.

Fältnamnen blir exakt som i JSON, och `format: date` blir `string`, inte `Date`.
