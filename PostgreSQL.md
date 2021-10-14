1. Install `pg`:

```bash
yarn packages/app add pg
```

and

```bash
yarn packages/app add --dev @types/pg
```

2. Apply this patch to add PostgreSQL support to your NestJS application:

<details>

```patch
From cad0589bcc8492191f0a6e96fdacc0e8a1d568f5 Mon Sep 17 00:00:00 2001
From: KillWolfVlad <KillWolfVlad@users.noreply.github.com>
Date: Sun, 19 Sep 2021 16:02:39 +0500
Subject: [PATCH] feat: add pg

---
 packages/app/.casc/config.yaml                | 14 ++++
 packages/app/.casc/values.yaml                | 24 +++++++
 .../infrastructure/config/dtos/configDto.ts   |  6 ++
 .../src/infrastructure/config/dtos/index.ts   |  2 +
 .../infrastructure/config/dtos/pgConfigDto.ts | 32 ++++++++++
 .../config/dtos/pgConnectionConfigDto.ts      | 30 +++++++++
 packages/app/src/infrastructure/index.ts      |  1 +
 .../infrastructure/infrastructureModule.ts    |  3 +
 packages/app/src/infrastructure/pg/index.ts   | 17 +++++
 .../app/src/infrastructure/pg/pgModule.ts     | 64 +++++++++++++++++++
 .../app/src/infrastructure/pg/tokens/index.ts | 18 ++++++
 .../pg/tokens/pgReadPoolToken.ts              | 17 +++++
 .../pg/tokens/pgWritePoolToken.ts             | 17 +++++
 13 files changed, 245 insertions(+)
 create mode 100644 packages/app/src/infrastructure/config/dtos/pgConfigDto.ts
 create mode 100644 packages/app/src/infrastructure/config/dtos/pgConnectionConfigDto.ts
 create mode 100644 packages/app/src/infrastructure/pg/index.ts
 create mode 100644 packages/app/src/infrastructure/pg/pgModule.ts
 create mode 100644 packages/app/src/infrastructure/pg/tokens/index.ts
 create mode 100644 packages/app/src/infrastructure/pg/tokens/pgReadPoolToken.ts
 create mode 100644 packages/app/src/infrastructure/pg/tokens/pgWritePoolToken.ts

diff --git a/packages/app/.casc/config.yaml b/packages/app/.casc/config.yaml
index d1a0696..462e05d 100644
--- a/packages/app/.casc/config.yaml
+++ b/packages/app/.casc/config.yaml
@@ -1,5 +1,19 @@
 ################################################################################
 
+pg:
+  ##############################################################################
+  read:
+    connectionString: {{{PG_READ_CONNECTION_STRING}}}
+    connectionTimeout: {{{PG_READ_CONNECTION_TIMEOUT}}}
+    poolSize: {{{PG_READ_POOL_SIZE}}}
+  ##############################################################################
+  write:
+    connectionString: {{{PG_WRITE_CONNECTION_STRING}}}
+    connectionTimeout: {{{PG_WRITE_CONNECTION_TIMEOUT}}}
+    poolSize: {{{PG_WRITE_POOL_SIZE}}}
+
+################################################################################
+
 http:
   port: {{{HTTP_PORT}}}
   host: {{{HTTP_HOST}}}
diff --git a/packages/app/.casc/values.yaml b/packages/app/.casc/values.yaml
index 40383a6..fe22083 100644
--- a/packages/app/.casc/values.yaml
+++ b/packages/app/.casc/values.yaml
@@ -1,5 +1,29 @@
 ################################################################################
 
+PG_READ_CONNECTION_STRING:
+  local: postgresql://postgres:postgres@localhost:5432/postgres
+  default: null
+
+PG_READ_CONNECTION_TIMEOUT:
+  default: 60000
+
+PG_READ_POOL_SIZE:
+  default: 10
+
+################################################################################
+
+PG_WRITE_CONNECTION_STRING:
+  local: postgresql://postgres:postgres@localhost:5432/postgres
+  default: null
+
+PG_WRITE_CONNECTION_TIMEOUT:
+  default: 60000
+
+PG_WRITE_POOL_SIZE:
+  default: 10
+
+################################################################################
+
 HTTP_PORT:
   default: 8080
 
diff --git a/packages/app/src/infrastructure/config/dtos/configDto.ts b/packages/app/src/infrastructure/config/dtos/configDto.ts
index ac7e709..53cf9dd 100644
--- a/packages/app/src/infrastructure/config/dtos/configDto.ts
+++ b/packages/app/src/infrastructure/config/dtos/configDto.ts
@@ -19,8 +19,14 @@ import { IsDefined, ValidateNested } from "class-validator";
 
 import { HttpConfigDto } from "./httpConfigDto";
 import { LoggerConfigDto } from "./loggerConfigDto";
+import { PgConfigDto } from "./pgConfigDto";
 
 export class ConfigDto {
+  @Type(() => PgConfigDto)
+  @IsDefined()
+  @ValidateNested()
+  public readonly pg!: PgConfigDto;
+
   @Type(() => HttpConfigDto)
   @IsDefined()
   @ValidateNested()
diff --git a/packages/app/src/infrastructure/config/dtos/index.ts b/packages/app/src/infrastructure/config/dtos/index.ts
index b446f08..59937ee 100644
--- a/packages/app/src/infrastructure/config/dtos/index.ts
+++ b/packages/app/src/infrastructure/config/dtos/index.ts
@@ -17,3 +17,5 @@
 export * from "./configDto";
 export * from "./httpConfigDto";
 export * from "./loggerConfigDto";
+export * from "./pgConfigDto";
+export * from "./pgConnectionConfigDto";
diff --git a/packages/app/src/infrastructure/config/dtos/pgConfigDto.ts b/packages/app/src/infrastructure/config/dtos/pgConfigDto.ts
new file mode 100644
index 0000000..aad0507
--- /dev/null
+++ b/packages/app/src/infrastructure/config/dtos/pgConfigDto.ts
@@ -0,0 +1,32 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+import { Type } from "class-transformer";
+import { IsDefined, ValidateNested } from "class-validator";
+
+import { PgConnectionConfigDto } from "./pgConnectionConfigDto";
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
diff --git a/packages/app/src/infrastructure/config/dtos/pgConnectionConfigDto.ts b/packages/app/src/infrastructure/config/dtos/pgConnectionConfigDto.ts
new file mode 100644
index 0000000..ab2eca4
--- /dev/null
+++ b/packages/app/src/infrastructure/config/dtos/pgConnectionConfigDto.ts
@@ -0,0 +1,30 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+import { IsInt, IsString, Min } from "class-validator";
+
+export class PgConnectionConfigDto {
+  @IsString()
+  public readonly connectionString!: string;
+
+  @IsInt()
+  @Min(0)
+  public readonly connectionTimeout!: number;
+
+  @IsInt()
+  @Min(1)
+  public readonly poolSize!: number;
+}
diff --git a/packages/app/src/infrastructure/index.ts b/packages/app/src/infrastructure/index.ts
index f9bb302..b231eca 100644
--- a/packages/app/src/infrastructure/index.ts
+++ b/packages/app/src/infrastructure/index.ts
@@ -17,3 +17,4 @@
 export * from "./api";
 export * from "./config";
 export * from "./packageJson";
+export * from "./pg";
diff --git a/packages/app/src/infrastructure/infrastructureModule.ts b/packages/app/src/infrastructure/infrastructureModule.ts
index c3ecb2d..9d547fd 100644
--- a/packages/app/src/infrastructure/infrastructureModule.ts
+++ b/packages/app/src/infrastructure/infrastructureModule.ts
@@ -35,6 +35,7 @@ import { ConfigModule } from "./config/configModule";
 import { ExceptionsModule } from "./exceptions/exceptionsModule";
 import { HealthCheckModule } from "./healthCheck/healthCheckModule";
 import { PackageJsonModule } from "./packageJson/packageJsonModule";
+import { PgModule } from "./pg/pgModule";
 import { ConfigDto, ConfigEnvToken } from "./config";
 import { PackageJsonDto } from "./packageJson";
 
@@ -106,6 +107,8 @@ ApiTags("Infrastructure")(PromController);
       },
     }),
     HealthCheckModule,
+    // Extra modules
+    PgModule,
     // ExceptionsModule must be registered after all modules with exception filters
     ExceptionsModule,
   ],
diff --git a/packages/app/src/infrastructure/pg/index.ts b/packages/app/src/infrastructure/pg/index.ts
new file mode 100644
index 0000000..e784703
--- /dev/null
+++ b/packages/app/src/infrastructure/pg/index.ts
@@ -0,0 +1,17 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+export * from "./tokens";
diff --git a/packages/app/src/infrastructure/pg/pgModule.ts b/packages/app/src/infrastructure/pg/pgModule.ts
new file mode 100644
index 0000000..8fd9521
--- /dev/null
+++ b/packages/app/src/infrastructure/pg/pgModule.ts
@@ -0,0 +1,64 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+import { Global, Inject, Module, OnModuleDestroy } from "@nestjs/common";
+import { Pool } from "pg";
+
+import { ConfigDto, PgConnectionConfigDto } from "../config";
+
+import { PgReadPoolToken, PgWritePoolToken } from "./tokens";
+
+function createPgPool(pgConnectionConfig: PgConnectionConfigDto): Pool {
+  return new Pool({
+    connectionString: pgConnectionConfig.connectionString,
+    connectionTimeoutMillis: pgConnectionConfig.connectionTimeout,
+    max: pgConnectionConfig.poolSize,
+  });
+}
+
+@Global()
+@Module({
+  providers: [
+    {
+      provide: PgReadPoolToken,
+      inject: [ConfigDto, PgWritePoolToken],
+      useFactory: (config: ConfigDto, pgWritePool: Pool) =>
+        config.pg.write.connectionString === config.pg.read.connectionString
+          ? pgWritePool
+          : createPgPool(config.pg.read),
+    },
+    {
+      provide: PgWritePoolToken,
+      inject: [ConfigDto],
+      useFactory: (config: ConfigDto) => createPgPool(config.pg.write),
+    },
+  ],
+  exports: [PgReadPoolToken, PgWritePoolToken],
+})
+export class PgModule implements OnModuleDestroy {
+  public constructor(
+    @Inject(PgReadPoolToken) private readonly __pgReadPool: Pool,
+    @Inject(PgWritePoolToken) private readonly __pgWritePool: Pool,
+  ) {}
+
+  public async onModuleDestroy(): Promise<void> {
+    if (this.__pgReadPool !== this.__pgWritePool) {
+      await this.__pgReadPool.end();
+    }
+
+    await this.__pgWritePool.end();
+  }
+}
diff --git a/packages/app/src/infrastructure/pg/tokens/index.ts b/packages/app/src/infrastructure/pg/tokens/index.ts
new file mode 100644
index 0000000..abd9842
--- /dev/null
+++ b/packages/app/src/infrastructure/pg/tokens/index.ts
@@ -0,0 +1,18 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+export * from "./pgReadPoolToken";
+export * from "./pgWritePoolToken";
diff --git a/packages/app/src/infrastructure/pg/tokens/pgReadPoolToken.ts b/packages/app/src/infrastructure/pg/tokens/pgReadPoolToken.ts
new file mode 100644
index 0000000..65c0253
--- /dev/null
+++ b/packages/app/src/infrastructure/pg/tokens/pgReadPoolToken.ts
@@ -0,0 +1,17 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+export const PgReadPoolToken = Symbol("PgReadPoolToken");
diff --git a/packages/app/src/infrastructure/pg/tokens/pgWritePoolToken.ts b/packages/app/src/infrastructure/pg/tokens/pgWritePoolToken.ts
new file mode 100644
index 0000000..28d631d
--- /dev/null
+++ b/packages/app/src/infrastructure/pg/tokens/pgWritePoolToken.ts
@@ -0,0 +1,17 @@
+/*
+ * Copyright 2021 Byndyusoft
+ *
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+export const PgWritePoolToken = Symbol("PgWritePoolToken");
-- 
2.32.0
```

</details>

3. Optional apply this patch to add PostgreSQL support to example commands and queries:

<details>

```patch
From 5735f958778e9fd23961ece5af7d8559f740ee4f Mon Sep 17 00:00:00 2001
From: KillWolfVlad <KillWolfVlad@users.noreply.github.com>
Date: Sun, 19 Sep 2021 16:38:06 +0500
Subject: [PATCH] feat: add pg support to commands and queries

---
 .../src/dataAccess/users/createUserCommand.ts | 26 +++++++----
 .../src/dataAccess/users/getUserByIdQuery.ts  | 25 +++++++----
 .../src/dataAccess/users/listUsersQuery.ts    | 45 +++++++++++++------
 .../src/dataAccess/users/updateUserCommand.ts | 27 +++++++----
 4 files changed, 86 insertions(+), 37 deletions(-)

diff --git a/packages/app/src/dataAccess/users/createUserCommand.ts b/packages/app/src/dataAccess/users/createUserCommand.ts
index 0d8b90e..fdf68c3 100644
--- a/packages/app/src/dataAccess/users/createUserCommand.ts
+++ b/packages/app/src/dataAccess/users/createUserCommand.ts
@@ -15,23 +15,33 @@
  */
 
 import { TracingService } from "@byndyusoft/nest-opentracing";
-import { Injectable } from "@nestjs/common";
+import { Inject, Injectable } from "@nestjs/common";
+import { Pool } from "pg";
 
+import { PgWritePoolToken } from "~/src/infrastructure";
 import { CreateUserDto, UserDto } from "ᐸDtosᐳ";
 
 @Injectable()
 export class CreateUserCommand {
-  public constructor(private readonly __tracingService: TracingService) {}
+  public constructor(
+    @Inject(PgWritePoolToken) private readonly __pgWritePool: Pool,
+    private readonly __tracingService: TracingService,
+  ) {}
 
   public execute(options: CreateUserDto): Promise<UserDto> {
     return this.__tracingService.traceAsyncFunction(
       nameof(CreateUserCommand),
-      () => {
-        return Promise.resolve({
-          id: "1",
-          name: options.name,
-          email: options.email,
-        });
+      async () => {
+        const {
+          rows: [row],
+        } = await this.__pgWritePool.query<UserDto>(
+          `
+            INSERT INTO users(name, email)
+            VALUES ($1, $2) RETURNING id, name, email;`,
+          [options.name, options.email],
+        );
+
+        return row;
       },
     );
   }
diff --git a/packages/app/src/dataAccess/users/getUserByIdQuery.ts b/packages/app/src/dataAccess/users/getUserByIdQuery.ts
index 6cdb8d2..e597fe7 100644
--- a/packages/app/src/dataAccess/users/getUserByIdQuery.ts
+++ b/packages/app/src/dataAccess/users/getUserByIdQuery.ts
@@ -15,23 +15,32 @@
  */
 
 import { TracingService } from "@byndyusoft/nest-opentracing";
-import { Injectable } from "@nestjs/common";
+import { Inject, Injectable } from "@nestjs/common";
+import { Pool } from "pg";
 
+import { PgReadPoolToken } from "~/src/infrastructure";
 import { ParamsWithUserIdDto, UserDto } from "ᐸDtosᐳ";
 
 @Injectable()
 export class GetUserByIdQuery {
-  public constructor(private readonly __tracingService: TracingService) {}
+  public constructor(
+    @Inject(PgReadPoolToken) private readonly __pgReadPool: Pool,
+    private readonly __tracingService: TracingService,
+  ) {}
 
   public ask(options: ParamsWithUserIdDto): Promise<UserDto | null> {
     return this.__tracingService.traceAsyncFunction(
       nameof(GetUserByIdQuery),
-      () => {
-        return Promise.resolve({
-          id: options.id,
-          name: `user${options.id}`,
-          email: `user${options.id}@example.com`,
-        });
+      async () => {
+        const { rows } = await this.__pgReadPool.query<UserDto>(
+          `
+            SELECT id, name, email
+            FROM users
+            WHERE id = $1;`,
+          [options.id],
+        );
+
+        return rows.length === 0 ? null : rows[0];
       },
     );
   }
diff --git a/packages/app/src/dataAccess/users/listUsersQuery.ts b/packages/app/src/dataAccess/users/listUsersQuery.ts
index 82933ad..ad2fd4e 100644
--- a/packages/app/src/dataAccess/users/listUsersQuery.ts
+++ b/packages/app/src/dataAccess/users/listUsersQuery.ts
@@ -15,29 +15,48 @@
  */
 
 import { TracingService } from "@byndyusoft/nest-opentracing";
-import { Injectable } from "@nestjs/common";
+import { Inject, Injectable } from "@nestjs/common";
+import { Pool } from "pg";
 
+import { PgReadPoolToken } from "~/src/infrastructure";
 import { ListUsersQueryDto, UserDto } from "ᐸDtosᐳ";
 
 @Injectable()
 export class ListUsersQuery {
-  public constructor(private readonly __tracingService: TracingService) {}
+  public constructor(
+    @Inject(PgReadPoolToken) private readonly __pgReadPool: Pool,
+    private readonly __tracingService: TracingService,
+  ) {}
 
   public ask(options: ListUsersQueryDto): Promise<UserDto[]> {
     return this.__tracingService.traceAsyncFunction(
       nameof(ListUsersQuery),
-      () => {
-        return Promise.resolve(
-          Array.from({ length: options.pageSize }).map((_value, index) => {
-            const id = BigInt(index + 1) + BigInt(options.pageToken);
-
-            return {
-              id: String(id),
-              name: `user${id}`,
-              email: `user${id}@example.com`,
-            };
-          }),
+      async () => {
+        const { rows } = await this.__pgReadPool.query<UserDto>(
+          `
+            SELECT id, name, email
+            FROM users
+            WHERE CASE
+                    WHEN array_length($1::BIGINT[], 1) > 0 THEN id = ANY ($1)
+                    ELSE TRUE END
+              AND CASE
+                    WHEN array_length($2::TEXT[], 1) > 0 THEN name = ANY ($2)
+                    ELSE TRUE END
+              AND CASE
+                    WHEN array_length($3::TEXT[], 1) > 0 THEN email = ANY ($3)
+                    ELSE TRUE END
+            ORDER BY id DESC
+            LIMIT $4 OFFSET $5;`,
+          [
+            options.ids,
+            options.names,
+            options.emails,
+            options.pageSize,
+            options.pageToken,
+          ],
         );
+
+        return rows;
       },
     );
   }
diff --git a/packages/app/src/dataAccess/users/updateUserCommand.ts b/packages/app/src/dataAccess/users/updateUserCommand.ts
index 20f7352..73452ad 100644
--- a/packages/app/src/dataAccess/users/updateUserCommand.ts
+++ b/packages/app/src/dataAccess/users/updateUserCommand.ts
@@ -15,25 +15,36 @@
  */
 
 import { TracingService } from "@byndyusoft/nest-opentracing";
-import { Injectable } from "@nestjs/common";
+import { Inject, Injectable } from "@nestjs/common";
+import { Pool } from "pg";
 
+import { PgWritePoolToken } from "~/src/infrastructure";
 import { ParamsWithUserIdDto, UpdateUserDto, UserDto } from "ᐸDtosᐳ";
 
 @Injectable()
 export class UpdateUserCommand {
-  public constructor(private readonly __tracingService: TracingService) {}
+  public constructor(
+    @Inject(PgWritePoolToken) private readonly __pgWritePool: Pool,
+    private readonly __tracingService: TracingService,
+  ) {}
 
   public execute(
     options: ParamsWithUserIdDto & UpdateUserDto,
   ): Promise<UserDto | null> {
     return this.__tracingService.traceAsyncFunction(
       nameof(UpdateUserCommand),
-      () => {
-        return Promise.resolve({
-          id: options.id,
-          name: options.name ?? `user${options.id}`,
-          email: options.email ?? `user${options.id}@example.com`,
-        });
+      async () => {
+        const { rows } = await this.__pgWritePool.query<UserDto>(
+          `
+            UPDATE users
+            SET name  = COALESCE($1, name),
+                email = COALESCE($2, email)
+            WHERE id = $3
+            RETURNING id, name, email;`,
+          [options.name, options.email, options.id],
+        );
+
+        return rows.length === 0 ? null : rows[0];
       },
     );
   }
-- 
2.32.0
```

</details>
