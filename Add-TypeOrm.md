## https://docs.nestjs.com/techniques/database

# to add typeOrm you need to run

* yarn install --save @nestjs/typeorm typeorm

* remove mock file `packages/app/src/users/dataAccess/dataSource.ts`


***
in file `users/usersModule.ts` add dependence 

`import { TypeOrmModule } from "@nestjs/typeorm";`

`import * as entities from "ᐸEntitiesᐳ";`

`@Module({imports: [TypeOrmModule.forFeature(Object.values(entities))]} `
*** 
Create a module file pgModule.ts in [src/infrastructure/pg/pgModule.ts](https://github.com/Byndyusoft/nest-template/pull/97/files#diff-b2f8537c3df85dc14a5625784a4168e248d0727811ac7de68f478dc5b469f024)
```
import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";

import * as entities from "ᐸEntitiesᐳ";

import { ConfigDto } from "../config";
import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";

import * as entities from "ᐸEntitiesᐳ";

import { ConfigDto } from "../config";

@Module({
  imports: [
    TypeOrmModule.forRootAsync({
      inject: [ConfigDto],
      useFactory: (config: ConfigDto) => ({
        type: "postgres",
        entities: Object.values(entities),
        logging: "all",
        logger: "debug",
        extra: {
          max: config.pg.poolSize,
        },
        replication: {
          master: {
            url: config.pg.writeConnectionString,
          },
          slaves: [
            {
              url: config.pg.readConnectionString,
            },
          ],
        },
        connectTimeoutMS: config.pg.connectionTimeout,
      }),
    }),
  ],
})
export class PgModule {}
```
and in file [infrastructureModule.ts](https://github.com/Byndyusoft/nest-template/pull/97/files#diff-ca607ae1bf6e6f6d60cb064999aee3a95b88519d69353de8595fb71f6dd166da) add dependence on inports
