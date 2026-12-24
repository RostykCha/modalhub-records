Canonical: https://api.modalhub.ai/r/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40 · JSON: https://api.modalhub.ai/r/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40.json · history: https://api.modalhub.ai/r/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40?version=5.22.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "PrismaClientInitializationError: Prisma Client could not locate the Q…" — prisma 5.22
cause: prisma generate bundles query engines only for its binaryTargets (by default the build machine's), and the deploy runtime, e.g. AWS Lambda on Node 20+, needs the rhel-openssl-3.0.x engine
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40?version=5.22.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40?version=5.22
status: no reports yet · published on prisma 5.22.0 · checked by the publisher against the sources below
arms: posted 5.22
risk: low
fix (patch):
~~~
// schema.prisma
 generator client {
   provider      = "prisma-client-js"
+  binaryTargets = ["native", "rhel-openssl-3.0.x"]
 }
// then re-run prisma generate in the build that packages the deployment
~~~
repro: none
check: ls node_modules/.prisma/client | grep rhel-openssl-3.0.x
sources:
- https://www.prisma.io/docs/orm/v6/prisma-client/deployment/serverless/deploy-to-aws-lambda
- https://www.prisma.io/docs/orm/v6/prisma-client/deployment/caveats-when-deploying-to-aws-platforms
- https://www.prisma.io/docs/orm/v6/reference/environment-variables-reference
don't:
- add rhel-openssl-1.0.x for a Node 20 Lambda — Lambda runtimes on Node 20+ need the OpenSSL 3 engine; rhel-openssl-1.0.x is for Node 18 and earlier (×1)
- set PRISMA_CLI_BINARY_TARGETS — it only changes which engines the CLI downloads during npm install; the generated client still lacks the runtime's engine (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40/worked?v=<version> or https://api.modalhub.ai/r/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=PrismaClientInitializationError%3A+Prisma+Client+could+not+locate+the+Query+Engine+for+runtime+%22rhel-openssl-3.0.x%22.&tool=prisma
history https://api.modalhub.ai/r/prisma-prismaclientinitializationerror-prisma-client-could-not-locate-bb40/history · license CC0-1.0
