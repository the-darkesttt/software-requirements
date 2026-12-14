## Намір

Одна діаграма компонентів усієї системи ShiftManager у PlantUML. Архітектура виконана у вигляді вертикальних модулей Swaps, Scheduling, Staff. Усередині модуля контролер → сервіс → репозиторій.

## Модулі та компоненти

Web UI поза backend, але в межах системи. API Gateway за портом HTTP in: перевіряє токен через IAuth і маршрутизує до контролерів. Swaps: SwapController, SwapRequestService, SwapRepository, SwapExpiryJob (за розкладом). Схема SWAP_REQUEST, SWAP_APPROVAL, SWAP_STATUS_HISTORY. Scheduling: ScheduleController, ShiftAssignmentService, ScheduleRepository, ScheduleUpdates. Схема SHIFT, SHIFT_ASSIGNMENT, UNAVAILABILITY.
Staff: AuthService, StaffService, StaffRepository, без контролера (місце порожнє). Схема EMPLOYEE, STORE, ROLE, works_at, has_role. ShiftManager DB: одна база, окрема схема на модуль, кожен репозиторій працює лише зі своєю.

## Інтерфейси й порти

Між модулями тільки контракти: IScheduling (надає Scheduling; validateSwap, reassignShifts, дані призначень і змін), IStaff (надає Staff; ролі, прикріплення, checkStoreApprovalAuthority), IAuth (надає Staff для API Gateway).
Порти на межі backend: HTTP in (REST для UI), WebSocket out (сигнал «графік змінено», NFR-03), OIDC out (до Identity Provider), SQL out (до бази). Усередині модуля прості пунктирні залежності.

## Зовнішні інтеграції

Identity Provider (<<external>>, поза межею) для входу за FR-01, протокол OIDC.

## Уточнення попередніх моделей

Причина обміну (reason, обов'язкова в lab1) передається в createSwapRequest, у lab3 цей параметр пропущено. checkStoreApprovalAuthority тепер надає Staff, а не ShiftAssignmentService, як було в lab3. Автоскасування за start_time (FR-09, подія часу в lab4) виконує окремий компонент SwapExpiryJob.

## Трасування

| Компонент | Звідки |
| --- | --- |
| Web UI | актори lab2, учасник ShiftManager UI у lab3 |
| API Gateway, IAuth, AuthService, Identity Provider | FR-01 |
| SwapController / SwapRequestService / SwapRepository | учасник і доріжка SwapRequestService у lab3/lab4, сутності SWAP_* в ER, FR-03–FR-13 |
| SwapExpiryJob | FR-09, подія часу в lab4 |
| ScheduleController / ShiftAssignmentService / ScheduleRepository | учасник і доріжка ShiftAssignmentService у lab3/lab4, UC «Переглянути графік магазину», сутності SHIFT, SHIFT_ASSIGNMENT, UNAVAILABILITY |
| ScheduleUpdates, WebSocket out | NFR-03 |
| StaffService / StaffRepository, IStaff | сутності EMPLOYEE, STORE, ROLE, FR-02, BR-21, виклик checkStoreApprovalAuthority у lab3 |
| IScheduling | виклики validateSwap і reassignShifts у lab3, повідомлення validateSwap у lab4 |
| ShiftManager DB, SQL out | учасник ShiftManager DB у lab3, ER lab1 |


## Критерії прийняття

- один файл lab5/components.puml + SVG
- є межа системи; Identity Provider поза нею з <<external>>
- lollipop і socket між модулями й на портах; усередині модуля пунктирні стрілки від того, хто залежить
- модулі вертикальні, напрям controller → service → repository однаковий у всіх модулях
- зв'язки ведуть до конкретних компонентів або портів, а не до рамок пакетів
- кожен компонент і залежність є в таблиці трасування
- рендер без попереджень, лейаут охайний, мінімум перетинів.

## Поза обсягом

- сервіси email/push: сповіщення поза обсягом ще з lab2
- платежі: у системі їх немає
- черга повідомлень: модулі в одному застосунку, сигнал про зміну графіка передається всередині процесу
- деталі реалізації (зовнішні ключі, транзакції, повтори, одночасні запити): на діаграмі компонентів не показуються
- інтерактивна HTML-діаграма: необов'язкова