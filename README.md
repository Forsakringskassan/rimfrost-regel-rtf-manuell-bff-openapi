# OpenAPI-specifikation för RTF manuell BFF

Beskriver API:t mellan `rimfrost-regel-rtf-manuell-fe` och `rimfrost-regel-rtf-manuell-bff`. `openapi.yaml`
är kontraktet: både BFF:ens Java-interface och FE:ns TypeScript-typer genereras från den, så de
två kan inte glida isär utan att något bygge blir rött.

## Ändra API:t

1. Ändra `openapi.yaml` i en PR.
2. Efter merge: kör workflowen **Bundle API Release**. Den skapar en tagg (t.ex. `0.2.0`) och
   publicerar Maven-artefakterna.
3. Uppdatera versionen i BFF:en. Renovate öppnar en PR med den nya taggen i FE:n. Bygget blir
   rött där koden inte stämmer med den nya specen. Rätta i samma PR.

## BFF (Java)

```xml
<dependency>
  <groupId>se.fk.rimfrost.regel.rtf.manuell.bff</groupId>
  <artifactId>rimfrost-regel-rtf-manuell-bff-openapi-jaxrs-spec</artifactId>
  <version>0.1.0</version>
</dependency>
```

Controllern implementerar det genererade interfacet och returnerar de genererade modellerna. Se
`RtfManuellBffController` i `rimfrost-regel-rtf-manuell-bff` för ett exempel.

## FE (TypeScript)

FE:n genererar typer med `openapi-typescript` från `openapi.yaml` på en release-tagg. Typerna
publiceras inte som npm-paket (npm-publiceringen togs bort i FKPOC-846).

1. `npm install -D openapi-typescript`
2. I `package.json`:

   ```json
   "generate:api": "openapi-typescript https://raw.githubusercontent.com/Forsakringskassan/rimfrost-regel-rtf-manuell-bff-openapi/0.1.0/openapi.yaml -o src/generated/bff.d.ts",
   "dev": "npm run generate:api && vite",
   "build": "npm run generate:api && vue-tsc -b && vite build"
   ```

3. Lägg `src/generated/` i `.gitignore`.
4. Exportera typerna med läsbara namn i `src/types.ts`:

   ```ts
   import type { components } from "./generated/bff";

   export type GetTaskResponse = components["schemas"]["GetTaskResponse"];
   ```

5. Låt Renovate bumpa taggen, i `renovate.json`:

   ```json
   "customManagers": [
     {
       "customType": "regex",
       "managerFilePatterns": ["/^package\\.json$/"],
       "matchStrings": [
         "raw\\.githubusercontent\\.com/(?<depName>Forsakringskassan/rimfrost-regel-rtf-manuell-bff-openapi)/(?<currentValue>[^/]+)/openapi\\.yaml"
       ],
       "datasourceTemplate": "github-tags",
       "versioningTemplate": "semver"
     }
   ]
   ```

6. Se till att FE-repot har en PR-workflow som kör `npm run build`. Annars blir en Renovate-PR
   som bryter typerna aldrig röd.

Fältnamnen blir exakt som i JSON, och `format: date` blir `string`, inte `Date`.
