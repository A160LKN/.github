# Политика безопасности · Security policy

[RU](#ru) · [EN](#en)

## RU

Эта политика действует для всех репозиториев A160LKN, в которых нет собственного `SECURITY.md`.

**Как сообщить об уязвимости.** Не создавайте публичный issue. Откройте вкладку **Security → Report a vulnerability** нужного репозитория — сообщение увидит только владелец. Если этот способ недоступен, напишите на [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) с темой «Security».

Опишите, что затронуто (репозиторий, версия или коммит, адрес демо), шаги воспроизведения и возможные последствия. Не прикладывайте чужие персональные данные.

**Что ожидать.** Подтверждение получения — в течение 5 рабочих дней. Затем — оценка, исправление и, если вы не против, упоминание в описании исправления.

**Границы проверки.** Демо-стенды работают на бесплатных тарифах и содержат только тестовые данные. Не проводите нагрузочное тестирование, перебор паролей и атаки на отказ в обслуживании; не обращайтесь к данным других пользователей. Сторонние сервисы (GitHub, Vercel, Render, Supabase) — вне рамок этой политики: сообщайте о них их владельцам.

## EN

This policy applies to every A160LKN repository that has no `SECURITY.md` of its own.

**Reporting a vulnerability.** Please do not open a public issue. Use **Security → Report a vulnerability** in the affected repository — only the owner will see the report. If that is unavailable, email [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) with the subject "Security".

Include what is affected (repository, version or commit, demo URL), steps to reproduce and the potential impact. Do not attach other people's personal data.

**What to expect.** Acknowledgement within 5 business days, followed by assessment, a fix and, if you wish, credit in the fix description.

**Scope.** Demo deployments run on free tiers and hold test data only. Please do not run load tests, password brute force or denial-of-service attacks, and do not access other users' data. Third-party services (GitHub, Vercel, Render, Supabase) are out of scope — report issues to their owners.
