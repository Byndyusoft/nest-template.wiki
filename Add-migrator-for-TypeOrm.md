Создать пакет используя эту инструкцию - [[add-mono-repo]]

Файловая структура миграторга должна содержать в себе

.env
```
# PostgreSQL connection string
PG_CONNECTION_STRING=postgresql://postgres:postgres@localhost:5432/postgres

# PostgreSQL connection timeout, default: "60000"
PG_CONNECTION_TIMEOUT=60000

# TypeORM migrations transaction mode,
# can be "each" or "all", default "each"
TYPEORM_MIGRATIONS_TRANSACTION_MODE=each
```
dataSource.ts
```
/*
 * Copyright 2022 Byndyusoft
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import "reflect-metadata";

import path from "path";

import dotenv from "dotenv";
import { DataSource } from "typeorm";

import * as entities from "ᐸEntitiesᐳ";

dotenv.config({
  path: path.join(process.cwd(), ".env"),
});

export const AppDataSource = new DataSource({
  type: "postgres",
  entities: Object.values(entities),
  migrations: ["dist/migrations/*.js"],
  migrationsTransactionMode:
    (process.env.TYPEORM_MIGRATIONS_TRANSACTION_MODE as
      | "all"
      | "each"
      | undefined) ?? "each",
  logger: "advanced-console",
  url: process.env.PG_CONNECTION_STRING as string,
  connectTimeoutMS: Number(process.env.PG_CONNECTION_TIMEOUT ?? "60000"),
});

```
Файлы миграции
/src/migrations/1634984193541.createTableUsers.ts
```
import { MigrationInterface, QueryRunner } from "typeorm";

export class CreateTableUsers1634984193541 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `CREATE TABLE "users"
       (
         "id"         BIGSERIAL NOT NULL,
         "name"       TEXT      NOT NULL,
         "email"      TEXT      NOT NULL,
         "version"    INTEGER   NOT NULL,
         "deleted_at" TIMESTAMP WITH TIME ZONE,

         CONSTRAINT "PK_a3ffb1c0c8416b9fc6f907b7433" PRIMARY KEY ("id")
       )`,
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP TABLE "users"`);
  }
}

```

В корневой `package.json` добавить
```
"start:migrator": "yarn packages/migrator run start",
"start:migrator:prod": "yarn packages/migrator run start:prod",
```