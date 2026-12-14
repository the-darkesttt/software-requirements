# Специфікація lab5

## Намір

Одна діаграма компонентів усієї системи ShiftManager у PlantUML. Архітектура виконана у вигляді вертикальних модулів Swaps, Scheduling, Staff. Усередині модуля контролер → сервіс → репозиторій.

## Модулі та компоненти

Web UI поза backend, але в межах системи. API Gateway за портом HTTP in: перевіряє токен через IAuth і маршрутизує до контролерів. Swaps: SwapController, SwapRequestService, SwapRepository, SwapExpiryJob (за розкладом). Схема SWAP_REQUEST, SWAP_APPROVAL, SWAP_STATUS_HISTORY. Scheduling: ScheduleController, ShiftAssignmentService, ScheduleRepository, ScheduleUpdates. Схема SHIFT, SHIFT_ASSIGNMENT, UNAVAILABILITY.
Staff: AuthService (клієнт OIDC, надає IAuth, зіставляє користувача з EMPLOYEE за унікальним email, BR-18), StaffService, StaffRepository, без контролера (місце порожнє). Схема EMPLOYEE, STORE, ROLE, works_at, has_role. ShiftManager DB: окремий процес усередині межі системи, одна база, окрема схема на модуль, кожен репозиторій працює лише зі своєю.

## Інтерфейси й порти

Між модулями тільки контракти, і в кожного є конкретні компоненти з обох боків:
- IScheduling надає ShiftAssignmentService (validateSwap, розрахунок результату обміну, reassignShifts, дані призначень, змін і start_time); використовують SwapRequestService і SwapExpiryJob;
- IStaff надає StaffService (ролі, прикріплення, checkStoreApprovalAuthority); використовують SwapRequestService, ShiftAssignmentService і ScheduleController;
- IAuth надає AuthService; використовує API Gateway;
- IScheduleUpdates надає ScheduleUpdates (сигнал «графік магазину змінено»); використовує SwapRequestService після збереження обміну.
Порти на межі backend: HTTP in (REST для UI), WebSocket out (сигнал «графік змінено», NFR-03), OIDC out (до Identity Provider), SQL out окремо для кожного модуля (sql swaps, sql scheduling, sql staff), кожен лише до своєї схеми. Усередині модуля прості пунктирні залежності.
- REST API і WS /schedule-events надає backend (lollipop на портах HTTP in і WebSocket out), Web UI їх використовує (socket); після сигналу Web UI заново запитує графік через HTTP. OIDC надає Identity Provider, SQL надає ShiftManager DB.

## Зовнішні інтеграції

Identity Provider (<<external>>, поза межею) для входу за FR-01, протокол OIDC.

## Уточнення попередніх моделей

Причина обміну (reason, обов'язкова в lab1) передається в createSwapRequest, у lab3 цей параметр пропущено. checkStoreApprovalAuthority тепер надає Staff, а не ShiftAssignmentService, як було в lab3. Автоскасування за start_time (FR-09, подія часу в lab4) виконує окремий компонент SwapExpiryJob.
Несумісні заявки це ті, що мають одне з двох замінених призначень (FR-10). Інші конфлікти графіка, які могли з'явитися після обміну, ловить повторна validateSwap перед approved цих заявок, тому окремий пошук не потрібен.
У lab4 «повторне рішення від того самого магазину» було сформульовано неточно: помилка лише в С3 (по одному рішенню від кожного магазину); у С2 потрібні два різні менеджери одного магазину (BR-13, BR-20, BR-22).

## Трасування

| Компонент | Звідки |
| --- | --- |
| Web UI | актори lab2, учасник ShiftManager UI у lab3 |
| API Gateway, IAuth, AuthService, Identity Provider | FR-01 |
| SwapController / SwapRequestService / SwapRepository | учасник і доріжка SwapRequestService у lab3/lab4, UC «Відкликати заявку» (FR-08), сутності SWAP_* в ER, FR-03–FR-11, FR-13, BR-13, BR-17, BR-20, BR-22 |
| SwapExpiryJob | FR-09, подія часу в lab4 |
| ScheduleController / ShiftAssignmentService / ScheduleRepository | учасник і доріжка ShiftAssignmentService у lab3/lab4, UC «Переглянути графік магазину», сутності SHIFT, SHIFT_ASSIGNMENT, UNAVAILABILITY, вибір призначень, планування змін і призначень та внесення недоступності (ER, BR-03–BR-09, BR-19, відповідь 1) |
| ScheduleUpdates, WebSocket out | NFR-03 |
| StaffService / StaffRepository, IStaff | сутності EMPLOYEE, STORE, ROLE, FR-02, BR-21, виклик checkStoreApprovalAuthority у lab3 |
| IScheduling | виклики validateSwap і reassignShifts у lab3, повідомлення validateSwap у lab4 |
| ShiftManager DB, SQL out | учасник ShiftManager DB у lab3, ER lab1 |
| HTTP in, REST API | виклики UI → сервіси в lab3 |
| OIDC out | FR-01 |
| контролер → сервіс → репозиторій у кожному модулі | виклики UI → сервіс → БД у lab3 |
| SwapRequestService → IScheduling, IStaff, IScheduleUpdates | validateSwap, reassignShifts, checkStoreApprovalAuthority у lab3; FR-02, FR-13; NFR-03 |
| ShiftAssignmentService, ScheduleController → IStaff | FR-06 (прикріплення для обміну), доступ до графіка (lab2, відповідь 11) |
| SwapExpiryJob → IScheduling, SwapRequestService | FR-09, подія часу в lab4 |
| AuthService → StaffRepository | пошук працівника за email (BR-18), відповідь 8 |


## Критерії прийняття

- один файл lab5/components.puml + SVG
- є межа системи; Identity Provider поза нею з <<external>>
- lollipop і socket між модулями й на портах; усередині модуля пунктирні стрілки від того, хто залежить.
- модулі вертикальні, напрям controller → service → repository однаковий у всіх модулях; у Staff контролера немає, його місце лишається порожнім
- зв'язки ведуть до конкретних компонентів або портів, а не до рамок пакетів
- кожен компонент і залежність є в таблиці трасування
- рендер без попереджень, лейаут охайний, мінімум перетинів.
- без довільних кольорів стрілок
- компоненти стоять на рівні своєї ролі (ScheduleUpdates — на рівні сервісів, SwapExpiryJob — на рівні контролерів, бо це точка входу за розкладом)

## Поза обсягом

- сервіси email/push: сповіщення поза обсягом ще з lab2
- платежі: у системі їх немає
- черга повідомлень: модулі в одному застосунку, сигнал про зміну графіка передається всередині процесу
- деталі реалізації (зовнішні ключі, транзакції, повтори, одночасні запити): на діаграмі компонентів не показуються
- інтерактивна HTML-діаграма: необов'язкова