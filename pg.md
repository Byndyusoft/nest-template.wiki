1. Install `pg`:

```bash
yarn add pg
```

and

```bash
yarn add -D @types/pg
```

2. Apply this patch to add PostgreSQL support to your NestJS application:

<details>

```patch
From d85dbc346b83f3a12a9d5830a4a132d63e899fb4 Mon Sep 17 00:00:00 2001
From: KillWolfVlad <KillWolfVlad@users.noreply.github.com>
Date: Fri, 13 Aug 2021 11:45:09 +0500
Subject: [PATCH] feat(pg): add pg

---
 .casc/config.yaml                             | 14 +++++
 .casc/values.yaml                             | 22 ++++++++
 src/infrastructure/config/dtos/config.dto.ts  |  6 +++
 src/infrastructure/config/dtos/index.ts       |  2 +
 .../config/dtos/pg-config.dto.ts              | 16 ++++++
 .../config/dtos/pg-connection-config.dto.ts   | 12 +++++
 src/infrastructure/index.ts                   |  1 +
 src/infrastructure/infrastructure.module.ts   |  3 ++
 src/infrastructure/pg/index.ts                |  1 +
 src/infrastructure/pg/pg.module.ts            | 51 +++++++++++++++++++
 src/infrastructure/pg/tokens/index.ts         |  2 +
 src/infrastructure/pg/tokens/pg-read.token.ts |  1 +
 .../pg/tokens/pg-write.token.ts               |  1 +
 13 files changed, 132 insertions(+)
 create mode 100644 src/infrastructure/config/dtos/pg-config.dto.ts
 create mode 100644 src/infrastructure/config/dtos/pg-connection-config.dto.ts
 create mode 100644 src/infrastructure/pg/index.ts
 create mode 100644 src/infrastructure/pg/pg.module.ts
 create mode 100644 src/infrastructure/pg/tokens/index.ts
 create mode 100644 src/infrastructure/pg/tokens/pg-read.token.ts
 create mode 100644 src/infrastructure/pg/tokens/pg-write.token.ts

diff --git a/.casc/config.yaml b/.casc/config.yaml
index 1a23e75..e2ba8a0 100644
--- a/.casc/config.yaml
+++ b/.casc/config.yaml
@@ -1,5 +1,19 @@
 ################################################################################
 
+pg:
+  ##############################################################################
+  read:
+    connectionString: {{{PG_READ_CONNECTION_STRING}}}
+    poolMin: {{{PG_READ_POOL_MIN}}}
+    poolMax: {{{PG_READ_POOL_MAX}}}
+  ##############################################################################
+  write:
+    connectionString: {{{PG_WRITE_CONNECTION_STRING}}}
+    poolMin: {{{PG_WRITE_POOL_MIN}}}
+    poolMax: {{{PG_WRITE_POOL_MAX}}}
+
+################################################################################
+
 http:
   port: {{{HTTP_PORT}}}
   host: {{{HTTP_HOST}}}
diff --git a/.casc/values.yaml b/.casc/values.yaml
index cb1e7b9..de36b40 100644
--- a/.casc/values.yaml
+++ b/.casc/values.yaml
@@ -1,5 +1,27 @@
 ################################################################################
 
+PG_READ_CONNECTION_STRING:
+  default: postgresql://postgres:postgres@localhost:5432/postgres
+
+PG_READ_POOL_MIN:
+  default: 0
+
+PG_READ_POOL_MAX:
+  default: 10
+
+################################################################################
+
+PG_WRITE_CONNECTION_STRING:
+  default: postgresql://postgres:postgres@localhost:5432/postgres
+
+PG_WRITE_POOL_MIN:
+  default: 0
+
+PG_WRITE_POOL_MAX:
+  default: 10
+
+################################################################################
+
 HTTP_PORT:
   default: 8080
 
diff --git a/src/infrastructure/config/dtos/config.dto.ts b/src/infrastructure/config/dtos/config.dto.ts
index 1d7bdf3..b20a087 100644
--- a/src/infrastructure/config/dtos/config.dto.ts
+++ b/src/infrastructure/config/dtos/config.dto.ts
@@ -19,8 +19,14 @@ import { Type } from "class-transformer";
 import { IsDefined, ValidateNested } from "class-validator";
 
 import { HttpConfigDto } from "./http-config.dto";
+import { PgConfigDto } from "./pg-config.dto";
 
 export class ConfigDto {
+  @Type(() => PgConfigDto)
+  @IsDefined()
+  @ValidateNested()
+  public readonly pg!: PgConfigDto;
+
   @Type(() => HttpConfigDto)
   @IsDefined()
   @ValidateNested()
diff --git a/src/infrastructure/config/dtos/index.ts b/src/infrastructure/config/dtos/index.ts
index 6fa5ac2..07ebbc2 100644
--- a/src/infrastructure/config/dtos/index.ts
+++ b/src/infrastructure/config/dtos/index.ts
@@ -16,3 +16,5 @@
 
 export * from "./config.dto";
 export * from "./http-config.dto";
+export * from "./pg-config.dto";
+export * from "./pg-connection-config.dto";
diff --git a/src/infrastructure/config/dtos/pg-config.dto.ts b/src/infrastructure/config/dtos/pg-config.dto.ts
new file mode 100644
index 0000000..1d070c3
--- /dev/null
+++ b/src/infrastructure/config/dtos/pg-config.dto.ts
@@ -0,0 +1,16 @@
+import { Type } from "class-transformer";
+import { IsDefined, ValidateNested } from "class-validator";
+
+import { PgConnectionConfigDto } from "./pg-connection-config.dto";
+
+export class PgConfigDto {
+  @Type(() => PgConnectionConfigDto)
+  @IsDefined()
+  @ValidateNested()
+  public readonly read!: PgConnectionConfigDto;
+
+  @Type(() => PgConnectionConfigDto)
+  @IsDefined()
+  @ValidateNested()
+  public readonly write!: PgConnectionConfigDto;
+}
diff --git a/src/infrastructure/config/dtos/pg-connection-config.dto.ts b/src/infrastructure/config/dtos/pg-connection-config.dto.ts
new file mode 100644
index 0000000..dedf850
--- /dev/null
+++ b/src/infrastructure/config/dtos/pg-connection-config.dto.ts
@@ -0,0 +1,12 @@
+import { IsNumber, IsString } from "class-validator";
+
+export class PgConnectionConfigDto {
+  @IsString()
+  public readonly connectionString!: string;
+
+  @IsNumber()
+  public readonly poolMin!: number;
+
+  @IsNumber()
+  public readonly poolMax!: number;
+}
diff --git a/src/infrastructure/index.ts b/src/infrastructure/index.ts
index 9fb0e0c..f504008 100644
--- a/src/infrastructure/index.ts
+++ b/src/infrastructure/index.ts
@@ -17,3 +17,4 @@
 export * from "./api";
 export * from "./bootstrap";
 export * from "./config";
+export * from "./pg";
diff --git a/src/infrastructure/infrastructure.module.ts b/src/infrastructure/infrastructure.module.ts
index 9145984..ec981ce 100644
--- a/src/infrastructure/infrastructure.module.ts
+++ b/src/infrastructure/infrastructure.module.ts
@@ -32,6 +32,7 @@ import { BootstrapModule } from "./bootstrap/bootstrap.module";
 import { ConfigModule } from "./config/config.module";
 import { ExceptionsModule } from "./exceptions/exceptions.module";
 import { HealthCheckModule } from "./health-check/health-check.module";
+import { PgModule } from "./pg/pg.module";
 
 ApiTags("Infrastructure")(PromController);
 
@@ -65,6 +66,8 @@ ApiTags("Infrastructure")(PromController);
       },
     }),
     HealthCheckModule,
+    // pg
+    PgModule,
     // ExceptionsModule must be registered after all modules with exception filters
     ExceptionsModule,
   ],
diff --git a/src/infrastructure/pg/index.ts b/src/infrastructure/pg/index.ts
new file mode 100644
index 0000000..d1ea1d7
--- /dev/null
+++ b/src/infrastructure/pg/index.ts
@@ -0,0 +1 @@
+export * from "./tokens";
diff --git a/src/infrastructure/pg/pg.module.ts b/src/infrastructure/pg/pg.module.ts
new file mode 100644
index 0000000..83c2062
--- /dev/null
+++ b/src/infrastructure/pg/pg.module.ts
@@ -0,0 +1,51 @@
+import { Global, Inject, Module, OnModuleDestroy } from "@nestjs/common";
+import _ from "lodash";
+import { Pool } from "pg";
+
+import { ConfigDto, PgConnectionConfigDto } from "../config";
+
+import { PgReadToken, PgWriteToken } from "./tokens";
+
+function createPgPool(config: PgConnectionConfigDto): Pool {
+  return new Pool({
+    connectionString: config.connectionString,
+    min: config.poolMin,
+    max: config.poolMax,
+  });
+}
+
+@Global()
+@Module({
+  providers: [
+    {
+      provide: PgReadToken,
+      inject: [ConfigDto, PgWriteToken],
+      useFactory: (config: ConfigDto, pgWrite: Pool) =>
+        _.isEqual(config.pg.read, config.pg.write)
+          ? pgWrite
+          : createPgPool(config.pg.read),
+    },
+    {
+      provide: PgWriteToken,
+      inject: [ConfigDto],
+      useFactory: (config: ConfigDto) => createPgPool(config.pg.write),
+    },
+  ],
+  exports: [PgReadToken, PgWriteToken],
+})
+export class PgModule implements OnModuleDestroy {
+  public constructor(
+    @Inject(PgReadToken)
+    private readonly __pgRead: Pool,
+    @Inject(PgWriteToken)
+    private readonly __pgWrite: Pool,
+  ) {}
+
+  public async onModuleDestroy(): Promise<void> {
+    if (this.__pgRead !== this.__pgWrite) {
+      await this.__pgRead.end();
+    }
+
+    await this.__pgWrite.end();
+  }
+}
diff --git a/src/infrastructure/pg/tokens/index.ts b/src/infrastructure/pg/tokens/index.ts
new file mode 100644
index 0000000..09c21f4
--- /dev/null
+++ b/src/infrastructure/pg/tokens/index.ts
@@ -0,0 +1,2 @@
+export * from "./pg-read.token";
+export * from "./pg-write.token";
diff --git a/src/infrastructure/pg/tokens/pg-read.token.ts b/src/infrastructure/pg/tokens/pg-read.token.ts
new file mode 100644
index 0000000..15e78cc
--- /dev/null
+++ b/src/infrastructure/pg/tokens/pg-read.token.ts
@@ -0,0 +1 @@
+export const PgReadToken = Symbol("PgReadToken");
diff --git a/src/infrastructure/pg/tokens/pg-write.token.ts b/src/infrastructure/pg/tokens/pg-write.token.ts
new file mode 100644
index 0000000..065b870
--- /dev/null
+++ b/src/infrastructure/pg/tokens/pg-write.token.ts
@@ -0,0 +1 @@
+export const PgWriteToken = Symbol("PgWriteToken");
-- 
2.32.0
```

</details>
