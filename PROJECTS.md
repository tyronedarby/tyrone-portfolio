# GitHub project selection

Reviewed public repositories belonging to [tyronedarby](https://github.com/tyronedarby) on November 25, 2026. Selection is an editorial judgment based on implementation depth, useful application workflows, documentation, and relevance to the portfolio's Java/backend positioning. Forks were excluded. Source review does not establish production readiness; the applications were not built or run as part of this portfolio update.

## Added projects

### Grand Line Oracle

Added at the user's request on December 11, 2026, with a prominent portfolio entry linking to the [live website](https://grandlineoracle.com/) and [source repository](https://github.com/tyronedarby/Grand-Line-Oracle).

- [Project README](https://github.com/tyronedarby/Grand-Line-Oracle/blob/main/README.md): public browsing, member publishing, theories, chapter discussions, prediction markets, virtual berries, wallets, rankings, and evidence images.
- [Composer manifest](https://github.com/tyronedarby/Grand-Line-Oracle/blob/main/composer.json): PHP, Laravel, and PHPUnit dependencies.
- [Market settlement service](https://github.com/tyronedarby/Grand-Line-Oracle/blob/main/app/Services/SettleMarket.php): database transactions, row locking, virtual-wallet payouts, refunds, and ledger records.
- [Wiki service](https://github.com/tyronedarby/Grand-Line-Oracle/blob/main/app/Services/OnePieceWiki.php): cached article searches and canonical citation resolution through the Wiki API.
- The live homepage returned successfully and displayed public theories, prediction markets, rankings, and community navigation. The repository includes feature tests; they were not executed during this portfolio edit.

### Personal Finance & Budget Management

Selected for its Python web layer and substantial relational database work.

- [Flask application](https://github.com/tyronedarby/Personal-Finance-and-Budget-Management-System/blob/main/Python/app.py): transaction create/edit/delete routes, amount validation with Decimal, category budget display, SQL joins, and aggregate overspending queries.
- [Database schema](https://github.com/tyronedarby/Personal-Finance-and-Budget-Management-System/blob/main/SQL/personal_finance_updated.sql): users, categories, transactions, budgets, savings goals, foreign keys, and constraints.

The portfolio describes savings goals as part of the schema, without claiming a goal-management UI or user authentication.

### Advanced JPA Relationship Mapping

Selected for depth directly relevant to Java backend work. Presented as a Spring Boot learning project, consistent with its educational structure and README.

- [DAO implementation](https://github.com/tyronedarby/09-spring-boot-jpa-advanced-mappings/blob/main/jpa-advanced-mappings-all-type/src/main/java/com/luv2code/cruddemo/dao/AppDAOImpl.java): EntityManager operations, transactional writes, and JPQL JOIN FETCH queries.
- [Course entity](https://github.com/tyronedarby/09-spring-boot-jpa-advanced-mappings/blob/main/jpa-advanced-mappings-all-type/src/main/java/com/luv2code/cruddemo/entity/Course.java): instructor, review, and student relationships; lazy loading and cascade configuration.
- [Student entity](https://github.com/tyronedarby/09-spring-boot-jpa-advanced-mappings/blob/main/jpa-advanced-mappings-all-type/src/main/java/com/luv2code/cruddemo/entity/Student.java): inverse many-to-many course mapping.

### Budget Tracker Mobile

Selected for multiple connected application workflows, local persistence, charts, and report generation.

- [Package manifest](https://github.com/tyronedarby/budget-tracker-mobile/blob/main/package.json): React Native, Expo, React Native Chart Kit, Expo Print, and Expo Sharing.
- [Storage service](https://github.com/tyronedarby/budget-tracker-mobile/blob/main/src/services/database.ts): AsyncStorage-backed transactions, categories, budget goals, and budget threshold checks.
- [Dashboard](https://github.com/tyronedarby/budget-tracker-mobile/blob/main/src/screens/DashboardScreen.tsx): charts and monthly/annual PDF generation.
- [Data context](https://github.com/tyronedarby/budget-tracker-mobile/blob/main/src/context/DataContext.tsx): shared refresh state.

The source uses React Native and AsyncStorage. The portfolio follows that evidence rather than the README's React/Tailwind description or the presence of an unused SQLite dependency.

### AnimeAlert

Selected for external API integration, reusable hooks, typed models, and persistent local state.

- [Application integration](https://github.com/tyronedarby/AnimeAlert/blob/main/AppWithTheme.tsx): connects the real-search and watchlist hooks.
- [Search hook](https://github.com/tyronedarby/AnimeAlert/blob/main/hooks/useRealAnimeSearch.ts): debouncing, pagination, loading/error states, and type/genre filtering.
- [Watchlist hook](https://github.com/tyronedarby/AnimeAlert/blob/main/hooks/useWatchlist.ts): AsyncStorage persistence, watching status, and progress updates.
- [Jikan service](https://github.com/tyronedarby/AnimeAlert/blob/main/services/api/jikanApi.ts): API requests and typed response conversion.

No claims of cloud sync, authenticated accounts, production availability, or AI recommendations were added.

## Existing projects and alternatives

The resume-based CRM story and [ToDoList](https://github.com/tyronedarby/ToDoList) remain on the page. No public repository clearly matching the resume's CRM was found, so no speculative link was attached to it.

Other reviewed candidates included CarRental, Spring MVC Security, and the Spring MVC employee directory. CarRental demonstrates rental flows and binary serialization, but its source does not enforce the role-based permissions described in its README. The selected JPA study adds more persistence depth, while the two mobile projects broaden the portfolio without repeating the existing desktop showcase.
