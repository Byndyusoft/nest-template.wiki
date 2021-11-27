1. Install `pg`:

```bash
yarn packages/app add pg && yarn packages/app add --dev @types/pg && yarn packages/app remove @nestjs/typeorm
```

2. Apply this patch to add PostgreSQL support to your NestJS application:

<details>

```patch
From 4a52897c24edf362fca7b9faf2d78099ce02f276 Mon Sep 17 00:00:00 2001
From: KillWolfVlad <KillWolfVlad@users.noreply.github.com>
Date: Sat, 27 Nov 2021 10:47:07 +0500
Subject: [PATCH] feat: add pg

---
 packages/app/src/infrastructure/index.ts      |  1 +
 packages/app/src/infrastructure/pg/index.ts   | 17 +++++
 .../app/src/infrastructure/pg/pgModule.ts     | 70 +++++++++++--------
 .../app/src/infrastructure/pg/tokens/index.ts | 18 +++++
 .../pg/tokens/pgReadPoolToken.ts              | 17 +++++
 .../pg/tokens/pgWritePoolToken.ts             | 17 +++++
 6 files changed, 112 insertions(+), 28 deletions(-)
 create mode 100644 packages/app/src/infrastructure/pg/index.ts
 create mode 100644 packages/app/src/infrastructure/pg/tokens/index.ts
 create mode 100644 packages/app/src/infrastructure/pg/tokens/pgReadPoolToken.ts
 create mode 100644 packages/app/src/infrastructure/pg/tokens/pgWritePoolToken.ts

diff --git a/packages/app/src/infrastructure/index.ts b/packages/app/src/infrastructure/index.ts
index f9bb302..b231eca 100644
--- a/packages/app/src/infrastructure/index.ts
+++ b/packages/app/src/infrastructure/index.ts
@@ -17,3 +17,4 @@
 export * from "./api";
 export * from "./config";
 export * from "./packageJson";
+export * from "./pg";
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
index be29f91..e83e8a0 100644
--- a/packages/app/src/infrastructure/pg/pgModule.ts
+++ b/packages/app/src/infrastructure/pg/pgModule.ts
@@ -14,38 +14,52 @@
  * limitations under the License.
  */
 
-import { Module } from "@nestjs/common";
-import { TypeOrmModule } from "@nestjs/typeorm";
+import { Global, Inject, Module, OnModuleDestroy } from "@nestjs/common";
+import { Pool } from "pg";
 
-import * as entities from "ᐸEntitiesᐳ";
+import { ConfigDto, PgConfigDto } from "../config";
 
-import { ConfigDto } from "../config";
+import { PgReadPoolToken, PgWritePoolToken } from "./tokens";
 
+function createPgPool(connectionString: string, pgConfig: PgConfigDto): Pool {
+  return new Pool({
+    connectionString,
+    connectionTimeoutMillis: pgConfig.connectionTimeout,
+    max: pgConfig.poolSize,
+  });
+}
+
+@Global()
 @Module({
-  imports: [
-    TypeOrmModule.forRootAsync({
+  providers: [
+    {
+      provide: PgReadPoolToken,
+      inject: [ConfigDto, PgWritePoolToken],
+      useFactory: (config: ConfigDto, pgWritePool: Pool) =>
+        config.pg.writeConnectionString === config.pg.readConnectionString
+          ? pgWritePool
+          : createPgPool(config.pg.readConnectionString, config.pg),
+    },
+    {
+      provide: PgWritePoolToken,
       inject: [ConfigDto],
-      useFactory: (config: ConfigDto) => ({
-        type: "postgres",
-        entities: Object.values(entities),
-        logging: "all",
-        logger: "debug",
-        extra: {
-          max: config.pg.poolSize,
-        },
-        replication: {
-          master: {
-            url: config.pg.writeConnectionString,
-          },
-          slaves: [
-            {
-              url: config.pg.readConnectionString,
-            },
-          ],
-        },
-        connectTimeoutMS: config.pg.connectionTimeout,
-      }),
-    }),
+      useFactory: (config: ConfigDto) =>
+        createPgPool(config.pg.writeConnectionString, config.pg),
+    },
   ],
+  exports: [PgReadPoolToken, PgWritePoolToken],
 })
-export class PgModule {}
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
2.34.1
```

</details>

Optional apply this patch to add PostgreSQL support to example commands and queries:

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
