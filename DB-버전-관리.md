# Flyway DB 마이그레이션 가이드

Dec 4, 2026 · @Huh Woo Sol

우리 프로젝트는 DB 테이블을 Flyway 마이그레이션 파일(`src/main/resources/db/migration`)로만 만들고 바꿉니다. 서버를 켜면 아직 적용되지 않은 파일이 자동으로 실행되고, 엔티티와 테이블이 어긋나면 서버가 뜨지 않습니다.

## 왜 도입했나

팀원마다 로컬 DB 구조가 달라서 같은 코드가 어떤 PC에서는 동작하고 어떤 PC에서는 실패했기 때문입니다.

도입 전에는 `sql/schema.sql`을 각자 직접 실행해 테이블을 만들었습니다. 이 방식에는 이런 문제가 있었습니다.

- 누군가 스키마를 바꿔도 다른 팀원 DB에는 자동으로 반영되지 않습니다.
- 내 DB가 어느 버전의 스키마로 만들어졌는지 알 방법이 없습니다.
- `ddl-auto`로 JPA가 테이블을 만들게 하면 FK, 기본값, 유니크 키가 SQL 파일과 다르게 생길 수 있습니다.

실제 사례로, `playlist_track`의 `position`이 바뀌기 전 스키마로 만든 DB에서는 곡 순서를 바꿀 때 `Duplicate entry '3-2' for key 'uk_playlist_position'` 오류가 났습니다. 코드는 최신인데 DB만 예전 구조였던 것입니다. Flyway를 쓰면 서버를 켜는 것만으로 모든 팀원의 DB가 같은 버전으로 맞춰집니다.

## 동작 방식

서버가 시작될 때 Flyway가 JPA보다 먼저 실행되어 DB를 최신 버전으로 맞춥니다.

1. Flyway가 DB의 `flyway_schema_history` 테이블을 읽어 이미 적용된 버전을 확인합니다. 테이블이 없으면 새로 만듭니다.
2. 적용된 파일의 체크섬(내용으로 계산한 값)을 지금 파일과 비교합니다. 하나라도 다르면 여기서 서버가 멈춥니다.
3. `db/migration`에서 아직 적용되지 않은 `V{번호}__{설명}.sql`을 번호 순서대로 실행하고, 결과를 이력 테이블에 한 줄씩 남깁니다.
4. JPA(`ddl-auto: validate`)가 엔티티의 테이블과 컬럼이 DB와 맞는지 검사합니다. 어긋나면 서버가 뜨지 않습니다.
5. 모두 통과하면 서버가 정상적으로 뜹니다.

지금 내 DB의 버전은 이렇게 확인할 수 있습니다.

```sql
SELECT installed_rank, version, description, success, installed_on
FROM flyway_schema_history
ORDER BY installed_rank;
```

## 설정

의존성 두 개와 설정 몇 줄이 전부입니다. MySQL용 모듈(`flyway-mysql`)은 Flyway 10부터 따로 추가해야 합니다.

`build.gradle`

```groovy
implementation 'org.springframework.boot:spring-boot-starter-flyway'
implementation 'org.flywaydb:flyway-mysql'
```

`src/main/resources/application.yaml`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate   # 테이블은 만들지 않고, 엔티티와 DB가 맞는지만 검사
  flyway:
    enabled: true          # classpath:db/migration 의 마이그레이션을 시작할 때 적용
```

`src/test/resources/application-test.yaml` (테스트는 H2 메모리 DB)

```yaml
spring:
  datasource:
    # 테스트 컨텍스트마다 다른 DB 이름을 써야 마이그레이션이 겹쳐 "table already exists"가 나지 않는다
    url: jdbc:h2:mem:playlist-${random.uuid};MODE=MySQL;DATABASE_TO_LOWER=TRUE;DB_CLOSE_DELAY=-1
  jpa:
    hibernate:
      ddl-auto: validate
```

| 파일·폴더 | 역할 |
| --- | --- |
| `src/main/resources/db/migration/V1__init.sql` | 초기 스키마 (테이블 9개). 예전 `sql/schema.sql`을 옮긴 것 |
| `flyway_schema_history` (DB 테이블) | 적용된 버전, 체크섬, 성공 여부 기록. Flyway가 자동으로 만든다 |
| 테스트 (H2, `MODE=MySQL`) | 운영과 같은 마이그레이션으로 테이블을 만들어 FK·기본값·인덱스까지 같게 검증 |

## 처음 세팅하기

빈 데이터베이스만 만들어 두고 서버를 켜면 됩니다. SQL을 직접 실행할 필요는 없습니다.

1. MySQL에 빈 데이터베이스를 만듭니다.

   ```sql
   CREATE DATABASE playlist CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
2. `.env`의 `DB_URL`이 그 데이터베이스를 가리키는지 확인합니다.
3. 서버를 실행합니다. 로그에 `Successfully applied 1 migration to schema ... now at version v1`이 나오면 성공입니다.

**Flyway 도입 전에 `schema.sql`로 테이블을 만든 DB는 그대로 쓸 수 없습니다.** 테이블은 있는데 이력 테이블이 없어서 Flyway가 어느 버전인지 판단하지 못하고 시작을 멈춥니다. 데이터베이스를 지우고 다시 만든 뒤 서버를 켜 주세요. 로컬 데이터는 모두 사라집니다.

```sql
DROP DATABASE playlist;
CREATE DATABASE playlist CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

## 스키마 바꾸는 법

기존 파일을 고치지 않고, 바꿀 내용만 담은 새 파일을 다음 번호로 추가합니다.

1. `db/migration`에서 가장 큰 번호를 확인하고 다음 번호로 파일을 만듭니다. 이름은 `V{번호}__{설명}.sql`이고, 밑줄은 **두 개**입니다.
2. 바꿀 내용만 SQL로 적습니다.

   ```sql
   -- V2__add_playlist_cover_url.sql
   ALTER TABLE playlist ADD COLUMN cover_url VARCHAR(500) NULL;
   ```
3. 같은 PR에서 엔티티도 함께 고칩니다. 하나만 바꾸면 `validate`에 걸려 서버가 뜨지 않습니다.
4. 로컬에서 서버를 켜고 `./gradlew test`를 돌려 MySQL과 H2 모두에서 적용되는지 확인합니다.
5. 머지되면 다른 팀원은 코드를 받고 서버를 켜기만 하면 자동으로 반영됩니다.

### 팀 규칙

- **머지된 마이그레이션 파일은 절대 수정하지 않습니다.** 공백 하나만 바꿔도 체크섬이 달라져 이미 적용한 모든 팀원의 서버가 뜨지 않습니다.
- **번호가 겹치지 않게 합니다.** 두 브랜치가 동시에 `V2`를 만들면 나중에 머지하는 쪽이 번호를 올립니다. PR을 올리기 전에 `main`의 최신 번호를 확인해 주세요.
- **H2와 MySQL에서 모두 동작하는 SQL만 씁니다.** 테스트도 같은 파일로 테이블을 만들기 때문입니다.
- **한 파일에는 한 가지 변경만 담습니다.** MySQL은 DDL을 되돌릴 수 없어서, 파일 중간에서 실패하면 일부만 적용된 채로 남습니다.

## 자주 만나는 오류

Flyway는 버전이 조금만 어긋나도 서버 시작을 멈춥니다. 잘못된 DB로 서비스가 돌아가는 것보다 시작할 때 바로 멈추는 편이 안전하다는 설계입니다. 로컬 DB는 지우고 다시 만드는 것이 대부분 가장 빠른 해결책입니다.

| 로그 메시지 | 원인 | 해결 |
| --- | --- | --- |
| `Found non-empty schema(s) ... but no schema history table` | Flyway 도입 전에 만든 DB라 이력 테이블이 없음 | DB를 지우고 다시 만든 뒤 서버 실행 |
| `Migration checksum mismatch for migration version N` | 이미 적용한 `VN` 파일의 내용이 바뀜 | 파일을 원래대로 되돌리고, 바꿀 내용은 새 번호 파일로 추가 |
| `Found more than one migration with version N` | 두 브랜치가 같은 번호를 쓴 채 머지됨 | 나중에 머지된 쪽 파일의 번호를 올림 |
| `Detected resolved migration not applied to database: N` | 내 DB가 이미 더 높은 버전인데 낮은 번호 파일이 새로 들어옴 | 새 파일의 번호를 최신보다 크게 바꿈 (로컬이면 DB 재생성도 가능) |
| `Detected applied migration not resolved locally: N` | `VN`이 있는 브랜치에서 서버를 켠 뒤, 그 파일이 없는 브랜치로 옮김 | 원래 브랜치로 돌아가거나 DB 재생성 |
| `Detected failed migration to version N` | `VN` 실행 중 SQL 오류. MySQL DDL은 되돌려지지 않아 일부만 적용됨 | SQL을 고친 뒤 로컬 DB 재생성 |
| `Schema-validation: missing column [...]` 또는 `wrong column type` | 엔티티와 마이그레이션이 서로 다름 (Flyway가 아니라 JPA `validate` 오류) | 빠진 쪽을 맞춤. DB를 바꿔야 하면 새 마이그레이션 추가 |

## FAQ

**`ddl-auto`를 `none`으로 두면 오류가 덜 나지 않나요?**

서버는 뜨지만 문제가 숨습니다. 엔티티와 테이블이 어긋난 채로 뜨면, 그 컬럼을 쓰는 API를 호출할 때서야 SQL 오류가 납니다. `validate`는 같은 문제를 서버 시작 시점에 알려 주므로 그대로 둡니다. 단, `validate`는 테이블·컬럼 존재와 타입만 보고 인덱스·유니크 키·기본값은 검사하지 않습니다.

**`ddl-auto: update`를 쓰면 더 편하지 않나요?**

`update`는 컬럼 추가만 하고 삭제·이름 변경·제약 변경은 하지 않습니다. 무엇이 바뀌었는지 기록도 남지 않아서, 팀원마다 DB가 달라지는 처음 문제가 그대로 남습니다.

**기존 DB를 지우지 않고 넘어오는 방법(baseline)은 없나요?**

`baseline-on-migrate`를 켜면 “지금 DB를 V1로 친다”고 표시만 하고 넘어갈 수 있습니다. 하지만 우리는 예전 구조로 만든 DB가 섞여 있어서, 실제로는 V1과 다른 DB가 V1로 표시될 수 있습니다. 이러면 도입 이유가 사라지므로 켜지 않았고, 로컬 DB는 한 번 지우고 다시 만들기로 했습니다. 운영 DB처럼 데이터를 지킬 수 없는 경우에만 구조가 V1과 같은지 확인한 뒤 baseline을 씁니다.

**잘못 만든 마이그레이션을 되돌릴 수 있나요?**

무료판 Flyway에는 되돌리기(undo) 기능이 없습니다. 머지 전이면 파일을 고치고 로컬 DB를 다시 만들면 됩니다. 머지 후라면 변경을 취소하는 새 파일(예: `V3__drop_playlist_cover_url.sql`)을 추가합니다.

**테스트는 왜 H2에서도 마이그레이션을 돌리나요?**

JPA가 만드는 테이블은 운영 스키마와 FK·기본값·유니크 키가 다를 수 있습니다. 같은 마이그레이션으로 만들어야 운영과 같은 제약 조건으로 테스트할 수 있고, 마이그레이션 파일의 문법 오류도 테스트에서 먼저 잡힙니다.
