## https://docs.nestjs.com/techniques/database

# to add typeOrm you need to run

* npm install --save @nestjs/typeorm typeorm

* remove mock file `packages/app/src/users/dataAccess/dataSource.ts`


***
replace dependence `from "./dataSource";` with  `from "typeorm";`  in all places
 


***
in file `users/usersModule.ts` add dependence 

`import { TypeOrmModule } from "@nestjs/typeorm";`

`import * as entities from "ᐸEntitiesᐳ";`

`@Module({imports: [TypeOrmModule.forFeature(Object.values(entities))]} `

remove dependency `Repository, DataSource`
***
### in places where the `Repository` is used, you need to add a decorator  
before

`private readonly userRepository: Repository<UserEntity>`

afetr

`@InjectRepository(UserEntity)`

`private readonly userRepository: Repository<UserEntity> `