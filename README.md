# Лаборатори №15 — Git workflow, PR review ба CI

## Оюутны мэдээлэл

- Хичээл: F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест
- Гүйцэтгэсэн: Х.Шийрэвнинж
- Оюутны код: B232270049
- Огноо: 2026.12.19
- Гүйцэтгэлийн хэлбэр: Ганцаарчилсан
- Репозитор: https://github.com/Shiirevninj/lab15-sqat

## Лабораторийн зорилго

Git workflow, Pull Request, Code Review болон CI Pipeline ашиглан
программ хангамжийн чанарыг баталгаажуулах үйл явцыг хэрэгжүүлэх.
Main branch-ийг хамгаалж, чанарын шаардлага хангаагүй кодыг
нийлүүлэхээс сэргийлэх механизмыг турших.

## Ажлын орчин

```text
openjdk version "21.0.13" 2026-10-20
OpenJDK Runtime Environment (build 21.0.13+9-1-deb13u2-Debian)
OpenJDK 64-Bit Server VM (build 21.0.13+9-1-deb13u2-Debian, mixed mode, sharing)
[1mApache Maven 3.9.9[m
Maven home: /usr/share/maven
Java version: 21.0.13, vendor: Debian, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "6.12.117+deb13-amd64", arch: "amd64", family: "unix"

```

GitHub Actions орчинд Temurin JDK 17 ашигласан.
Локал орчинд OpenJDK 21 ашигласан бөгөөд Maven төслийн
compiler release тохиргоо 17 байна.

## CI-ийн чанарын хаалганууд

| Хэрэгсэл | Зориулалт | Шаардлага |
|---|---|---|
| Checkstyle | Кодын хэв маяг шалгах | 0 зөрчил |
| JUnit 5 / Surefire | Нэгжийн тест ажиллуулах | Бүх тест амжилттай |
| JaCoCo | Кодын шугамын хамралт шалгах | Хамгийн багадаа 80% |
| GitHub Actions | CI автоматжуулах | build амжилттай |

Локал орчинд шалгах команд:

```bash
mvn -B verify
```

Starter төслийн үр дүн:

- Checkstyle: 0 зөрчил
- JUnit: 4 тест амжилттай
- JaCoCo: хамралтын шаардлага хангасан
- BUILD SUCCESS

Нотолгоо: [mvn-verify-start.txt](results/mvn-verify-start.txt)

## Хэсэг 1. Main branch хамгаалалт

GitHub дээр lab15-sqat нэртэй public репозитор үүсгэж,
main branch-д идэвхтэй ruleset тохируулсан.

### Ruleset тохиргоо

| Тохиргоо | Утга |
|---|---|
| Ruleset нэр | Protect main |
| Enforcement | Active |
| Target branch | main буюу default branch |
| Require pull request | Enabled |
| Required approvals | 0 (ганцаарчилсан) |
| Required status check | build |
| Require branches to be up to date | Enabled |
| Block force pushes | Enabled |
| Bypass list | Хоосон |

Нотолгоо: [branch-protection.json](results/branch-protection.json)

### Direct push хориглох туршилт

Main branch руу шууд өөрчлөлт push хийхэд GitHub
репозиторийн дүрмийн дагуу хүсэлтийг татгалзсан.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.        
remote: Review all repository rules at https://github.com/Shiirevninj/lab15-sqat/rules?ref=refs%2Fheads%2Fmain        
remote: 
remote: - Required status check "build" is expected.        
remote: 
remote: - Changes must be made through a pull request.        
remote: 
To https://github.com/Shiirevninj/lab15-sqat.git
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/Shiirevninj/lab15-sqat.git'

```

Энэ үр дүн нь main branch руу шууд өөрчлөлт оруулах
боломжгүй бөгөөд Pull Request болон CI шалгалтаар
дамжих шаардлагатайг баталсан.

## Хэсэг 2. PR #1 — Multiply болон Divide

PR: https://github.com/Shiirevninj/lab15-sqat/pull/1

Branch: feature/multiply-divide

Calculator класст үржүүлэх болон хуваах функц нэмсэн.
Хуваагч 0 үед IllegalArgumentException үүсгэхээр хэрэгжүүлсэн.
Бүхэл тоон хуваалтын бутархай хэсгийг тэг рүү чиглүүлэн
таслах Java хэлний үйлдлийг ашигласан.

### Нэмсэн тестүүд

| Тест | Оролт | Хүлээгдэх үр дүн |
|---|---|---|
| multiplyPositive | 3, 4 | 12 |
| multiplyByZero | 7, 0 | 0 |
| multiplyNegative | -3, 4 | -12 |
| divideBasic | 10, 2 | 5 |
| divideNegativeTruncation | -7, 2 | -3 |
| divideByZeroThrows | 10, 0 | IllegalArgumentException |
| divideZeroNumerator | 0, 5 | 0 |

Эхний commit-ийн дараа нийт 10 тест амжилттай ажилласан.
Review-ийн дараа нэмэлт тест оруулж нийт 11 тесттэй болсон.

| Үзүүлэлт | Эхний хувилбар | Review-ийн дараа |
|---|---|---|
| Checkstyle | 0 зөрчил | 0 зөрчил |
| JUnit | 10/10 | 11/11 |
| JaCoCo | PASS | PASS |
| CI | SUCCESS | SUCCESS |

Нотолгоо:

- [mvn-verify-pr1.txt](results/mvn-verify-pr1.txt)
- [mvn-verify-pr1-review.txt](results/mvn-verify-pr1-review.txt)
- [Эцсийн CI](https://github.com/Shiirevninj/lab15-sqat/actions/runs/50479921604)

PR #1-ийг squash merge хийсэн.

Merge commit: 2974f95

## Хэсэг 3. Code Review

Лабораторийг ганцаарчилсан хэлбэрээр гүйцэтгэсэн тул
өөрийн PR-ийг review-checklist.md файлын зургаан чиглэлийн
дагуу шалгасан.

PR #1-ийг 2026.12.17-ны 17:00:30 цагт үүсгэж,
2026.12.19-ний 19:00 цагаас inline review хийсэн.
Ингэснээр нэг цагийн завсарлагын шаардлагыг хангасан.

### Review-ийн шалгуур

1. Correctness — Кодын зөв байдал
2. Tests — Тестийн чанар
3. Readability — Уншигдах байдал
4. Security — Аюулгүй байдал
5. Design — Зохиомж
6. Process — Ажлын процесс

### PR #1-ийн review олдворууд

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| Divide функцийн тайлбар дутуу | Readability | Зөвшөөрсөн. Бүхэл тоон хуваалт болон exception-ийн тайлбар нэмсэн. |
| Тэгийг өөр тоонд хуваах тест дутуу | Tests | Зөвшөөрсөн. divideZeroNumerator тест нэмсэн. |
| int төрлийн үржүүлэх үйлдэл overflow үүсгэх боломжтой | Correctness | Одоогийн шаардлагад тусгай зохицуулалт заагаагүй тул өөрчлөөгүй. |
| PR-ийн хэмжээ 200 мөрөөс хэтэрсэн | Process | Ихэнх мөр нь шаардлагатай туршилтын лог байсан тул PR-ийг дахин хуваагаагүй. |

Inline review-ийн холбоос:

- [Divide функцийн тайлбар](https://github.com/Shiirevninj/lab15-sqat/pull/1#discussion_r4987492435)
- [Нэмэлт тестийн санал](https://github.com/Shiirevninj/lab15-sqat/pull/1#discussion_r4987493748)

### AI review

ChatGPT ашиглан PR #1-ийн diff-ийг зургаан чиглэлээр
шинжилж, боломжит сайжруулалтуудыг тодорхойлсон.
AI-ийн санал бүрийг үнэлж, зөвшөөрсөн болон няцаасан
шийдвэрээ PR-ийн сэтгэгдэлд бичсэн.

AI review нь бие даасан хүний review биш бөгөөд
өөрийн review хийхэд туслах хэрэгсэл болгон ашигласан.

Нотолгоо: [review-ai.md](review-ai.md)

## Хэсэг 4. PR #2 — CI-ийн чанарын хаалганы туршилт

PR: https://github.com/Shiirevninj/lab15-sqat/pull/2

Branch: feature/percent

Calculator класст хувь тооцоолох percentOf функц нэмэх
явцад CI-ийн чанарын хаалгуудыг үе шаттай туршсан.

### Commit 1 — Checkstyle FAILURE

Commit: 20c620d

Дараах алдаатай кодыг зориуд нэмсэн.

```java
public double Percent_Of(int a, int b) {
    if (b == 0) return 0;
    return a*100.0/b;
}
```

Илэрсэн зөрчлүүд:

| Checkstyle дүрэм | Зөрчлийн тоо |
|---|---:|
| MethodName | 1 |
| NeedBraces | 1 |
| WhitespaceAround | 4 |
| Нийт | 6 |

Логийн гол мөрүүд:

```text
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[37,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[37,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[37,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[37,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]

```

Checkstyle нь Maven-ийн validate үе шатанд ажилладаг.
Энэ шатанд алдаа гарсан тул Maven цааш үргэлжлээгүй.
Иймээс test үе шатны JUnit болон verify үе шатны
JaCoCo хамралтын шалгалт ажиллаагүй.

GitHub CI: FAILURE

Merge state: BLOCKED

Нотолгоо:

- [Checkstyle лог](results/pr2-1-checkstyle.txt)
- [GitHub Actions](https://github.com/Shiirevninj/lab15-sqat/actions/runs/50480362353)

### Commit 2 — JaCoCo FAILURE

Commit: a2ac1ee

Функцийн нэршил, if блокийн хаалт болон операторын
хоорондох зайг зассан боловч шинэ тест нэмээгүй.

```java
public double percentOf(int a, int b) {
    if (b == 0) {
        return 0;
    }
    return a * 100.0 / b;
}
```

Checkstyle 0 зөрчилтэй болж, өмнөх 11 тест амжилттай
ажилласан. Гэвч шинэ функц тестгүй байсан учраас
кодын шугамын хамралт 70% болж буурсан.

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.147 s -- in mn.edu.must.sqat.CalculatorTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE

```

Шаардлагатай хамралт 80% боловч бодит хамралт 70%
байсан тул JaCoCo шалгалт амжилтгүй болсон.

GitHub CI: FAILURE

Merge state: BLOCKED

Нотолгоо:

- [JaCoCo лог](results/pr2-2-coverage.txt)
- [GitHub Actions](https://github.com/Shiirevninj/lab15-sqat/actions/runs/50480521155)

### Commit 3 — BUILD SUCCESS

Commit: 9a3d97e

percentOf функцэд гурван шинэ тест нэмсэн.

| Тест | Оролт | Хүлээгдэх үр дүн |
|---|---|---|
| percentOfBasic | 25, 100 | 25.0 |
| percentOfFraction | 1, 8 | 12.5 |
| percentOfZeroDenominator | 10, 0 | 0.0 |

Нийт 14 тест амжилттай болж, кодын хамралт 100%-д хүрсэн.

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.148 s -- in mn.edu.must.sqat.CalculatorTest
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS

```

GitHub CI: SUCCESS

Merge state: CLEAN

Нотолгоо:

- [Амжилттай build-ийн лог](results/pr2-3-green.txt)
- [JaCoCo CSV](results/pr2-3-jacoco.csv)
- [GitHub Actions](https://github.com/Shiirevninj/lab15-sqat/actions/runs/50480735099)

### Commit 4 — Review-ийн сайжруулалт

PR #2 дээр нэмэлт self-review хийж, хоёр inline
сэтгэгдэл болон тэдгээрийн хариултыг хадгалсан.

| Олдвор | Checklist | Хийсэн засвар |
|---|---|---|
| percentOf функцийн тайлбар дутуу | Readability | Javadoc тайлбар нэмсэн. |
| Сөрөг тооны тест дутуу | Tests | percentOfNegative тест нэмсэн. |

Нэмэлт тест:

```java
@Test
@DisplayName("percentOf: сөрөг тооны хувь")
void percentOfNegative() {
    assertEquals(-25.0, calc.percentOf(-25, 100), 0.001);
}
```

Inline review-ийн холбоос:

- [Функцийн тайлбар](https://github.com/Shiirevninj/lab15-sqat/pull/2#discussion_r4987556653)
- [Сөрөг тооны тест](https://github.com/Shiirevninj/lab15-sqat/pull/2#discussion_r4987559387)

Review-ийн дараа нийт 15 тест амжилттай ажилласан.

Нотолгоо:

- [Review-ийн дараах лог](results/pr2-4-review.txt)
- [GitHub Actions](https://github.com/Shiirevninj/lab15-sqat/actions/runs/50481405303)

### CI туршилтын нэгдсэн үр дүн

| Үзүүлэлт | Commit 1 | Commit 2 | Commit 3 | Commit 4 |
|---|---|---|---|---|
| Checkstyle | 6 зөрчил | 0 | 0 | 0 |
| JUnit | Ажиллаагүй | 11/11 | 14/14 | 15/15 |
| JaCoCo | Ажиллаагүй | 70% | 100% | 100% |
| Build | FAILURE | FAILURE | SUCCESS | SUCCESS |
| GitHub CI | FAILURE | FAILURE | SUCCESS | SUCCESS |

PR #2-ыг squash merge хийсэн.

Merge commit: 5c20258

Main branch-ийн эцсийн CI:
https://github.com/Shiirevninj/lab15-sqat/actions/runs/50481497973

## Эцсийн үр дүн

| Үзүүлэлт | Үр дүн |
|---|---|
| Нийт нэгжийн тест | 15 |
| Амжилттай тест | 15 |
| Тестийн алдаа | 0 |
| Checkstyle зөрчил | 0 |
| Line coverage | 10/10 буюу 100% |
| Branch coverage | 4/4 буюу 100% |
| Instruction coverage | 38/38 буюу 100% |
| Method coverage | 6/6 буюу 100% |
| Complexity coverage | 8/8 буюу 100% |
| Main branch CI | SUCCESS |
| PR #1 | MERGED |
| PR #2 | MERGED |

100%-ийн хамралт нь кодын бүх мөр болон салаа тестээр
ажилласныг илэрхийлэх боловч программд огт алдаа
байхгүй гэсэн баталгаа биш юм.

## Дүгнэлт

Энэхүү лабораторийн ажлаар Git workflow, Pull Request,
Code Review болон CI Pipeline ашиглан программ хангамжийн
чанарыг баталгаажуулах процессыг хэрэгжүүлсэн.
Өөрийн review хийх явцад CI илрүүлээгүй функцийн тайлбар
болон нэмэлт тестийн хэрэгцээг тодорхойлсон.
Checkstyle шалгалт кодын бичиглэлийн зургаан зөрчлийг
автоматаар илрүүлж, build-ийг зогсоосон.
JaCoCo нь бүх тест амжилттай байсан ч кодын хамралт
70% болж буурсныг илрүүлсэн.
Branch protection нь чанарын шаардлага хангаагүй кодыг
main branch руу нийлүүлэхээс хамгаалж байгааг баталсан.
Өөрчлөлтийг жижиг хэсгүүдэд хувааж, commit бүрийн дараа
CI ажиллуулах нь алдааг хурдан илрүүлж засахад үр дүнтэй
байсан.
Цаашид курсын болон багийн төслүүддээ Pull Request,
Code Review, автомат тест болон CI-ийн чанарын
хаалгуудыг ашиглана.

## Нотолгооны файлууд

Бүх туршилтын бодит гаралтыг results/ хавтаст хадгалсан.

- versions.txt
- branch-protection.json
- direct-push-rejected.txt
- mvn-verify-start.txt
- mvn-verify-pr1.txt
- mvn-verify-pr1-review.txt
- pr2-1-checkstyle.txt
- pr2-2-coverage.txt
- pr2-3-green.txt
- pr2-3-jacoco.csv
- pr2-4-review.txt

## Ажлын урсгал

Feature branch → Pull Request → Review → CI → Merge

Main branch руу шууд push хийхгүй бөгөөд чанарын
шалгалтуудыг амжилттай давсны дараа merge хийнэ.
