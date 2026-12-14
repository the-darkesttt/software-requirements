# ShiftManager — питання до діаграми компонентів

## Межа системи та склад модулів

1. Що охоплює «вся система» для планування графіка й обліку недоступності? Чи показувати створення змін і призначень, ручне редагування графіка та внесення UNAVAILABILITY як доступні операції, чи тільки використання цих даних під час обміну й перегляду графіка?

   [00-intent.md](00-intent.md) · [lab1/spec.md](../../lab1/spec.md) · [lab2/spec.md](../../lab2/spec.md)

   **Відповідь:**

2. Де провести межу ShiftManager відносно ShiftManager UI та ShiftManager DB? Які з портів HTTP, WebSocket, SQL і OIDC перетинають цю межу, а які з’єднують внутрішні компоненти?

   [00-intent.md](00-intent.md) · [lab3/spec.md](../../lab3/spec.md) · [lab4/spec.md](../../lab4/spec.md)

   **Відповідь:**

3. Як організовано backend для Swaps, Scheduling і Staff — модулі одного застосунку чи окремі процеси? Чи є спільний компонент API перед контролерами, чи API надають самі контролери?

   [00-intent.md](00-intent.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml)

   **Відповідь:**

4. Як назвати контролери й репозиторії трьох модулів та сервіс Staff? Які операції контролера Staff потрібні UI, якщо в lab2 немає окремого прецеденту для роботи з персоналом?

   [00-intent.md](00-intent.md) · [lab2/use-case.puml](../../lab2/use-case.puml) · [lab3/spec.md](../../lab3/spec.md)

   **Відповідь:**


## Дані й доступ до БД

5. Який остаточний розподіл дев’яти сутностей між схемами? У lab3 за SwapRequestService закріплено SWAP_REQUEST, SWAP_APPROVAL, SWAP_STATUS_HISTORY, за ShiftAssignmentService — SHIFT_ASSIGNMENT, SHIFT, UNAVAILABILITY та роботу з ролями й прикріпленнями. Що переходить до Staff і хто володіє EMPLOYEE, STORE, ROLE та зв’язками works_at і has_role?

   [lab1/model.mmd](../../lab1/model.mmd) · [lab3/spec.md](../../lab3/spec.md) · [00-intent.md](00-intent.md)

   **Відповідь:**

6. Як реалізувати міжсхемні зв’язки offered, requested, creates, decides, represented_in, changes_status та посилання змін і призначень на довідники? Чи допускаються зовнішні ключі між схемами і як обмежено SQL-доступ кожного репозиторію за правила «між модулями тільки інтерфейси»?

   [lab1/model.mmd](../../lab1/model.mmd) · [00-intent.md](00-intent.md)

   **Відповідь:**

7. У lab1 SWAP_REQUEST.reason обов’язковий, але в С1 і С3 його немає ні в createSwapRequest, ні в insertSwapRequest. Звідки береться причина заявки і через які контракти вона потрапляє до БД?

   [lab1/spec.md](../../lab1/spec.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab3/seq-c3.puml](../../lab3/seq-c3.puml)

   **Відповідь:**


## Вхід і права доступу

8. Який компонент є клієнтом OIDC для зовнішнього Identity Provider, хто перевіряє автентифікацію за FR-01 і як ідентичність користувача зіставляється з EMPLOYEE.id, якщо ER не містить ідентифікатора провайдера?

   [00-intent.md](00-intent.md) · [lab1/model.mmd](../../lab1/model.mmd) · [lab2/requirements.md](../../lab2/requirements.md)

   **Відповідь:**

9. Для getSwapRequestWithHistory у lab3 повертаються лише дані заявки, рішень та історії. Через які інтерфейси компонент перевірки FR-13 визначає учасників, обидва магазини й повноваження менеджера до повернення даних? Як UI виконує обов’язковий перегляд перед рішенням?

   [lab2/use-case.puml](../../lab2/use-case.puml) · [lab2/requirements.md](../../lab2/requirements.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab4/process.puml](../../lab4/process.puml)

   **Відповідь:**

10. У С1–С5 checkStoreApprovalAuthority виконує ShiftAssignmentService. Після виділення Staff хто надає цей контракт для згоди й відмови за FR-02 та BR-21? Чи Swaps викликає Staff напряму, чи через Scheduling?

   [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab3/seq-c4.puml](../../lab3/seq-c4.puml) · [lab2/requirements.md](../../lab2/requirements.md) · [lab1/spec.md](../../lab1/spec.md)

   **Відповідь:**


## Подання та рішення

11. У lab4 SwapRequestService визначає тип обміну й право автора до validateSwap. Який контракт дає йому за двома ідентифікаторами призначень дані про працівників, магазини й ролі для цієї перевірки, зокрема для менеджера-автора в С3?

   [lab4/spec.md](../../lab4/spec.md) · [lab3/seq-c3.puml](../../lab3/seq-c3.puml)

   **Відповідь:**

12. BR-01 дозволяє працювати без прикріплення, а FR-06 вимагає прикріплення до магазину отримуваної зміни. Як розмежувати перевірки для звичайного призначення й обміну та хто надає дані works_at для validateSwap?

   [lab1/spec.md](../../lab1/spec.md) · [lab2/requirements.md](../../lab2/requirements.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml)

   **Відповідь:**

13. Які контракти використовує ShiftAssignmentService при поданні та перед approved для перевірки різних active призначень різних працівників, початку змін, ролей, недоступності, перетину й суміжності в усіх магазинах? Де забезпечуються місткість і унікальність чинного призначення за BR-04 і BR-07?

   [lab1/spec.md](../../lab1/spec.md) · [lab3/spec.md](../../lab3/spec.md) · [lab3/seq-c5.puml](../../lab3/seq-c5.puml) · [lab4/process.puml](../../lab4/process.puml)

   **Відповідь:**

14. Хто визначає потрібний склад погоджень, фіксує автоматичну згоду автора-учасника в С1/С2 і відрізняє її від створення заявки менеджером у С3? Як цей компонент отримує дані для перевірки заборони погоджувати власний обмін від імені магазину?

   [lab1/spec.md](../../lab1/spec.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab3/seq-c2.puml](../../lab3/seq-c2.puml) · [lab3/seq-c3.puml](../../lab3/seq-c3.puml) · [lab4/spec.md](../../lab4/spec.md)

   **Відповідь:**

15. У С2 потрібні два різні менеджери одного магазину, а lab4 згадує повторне рішення від того самого магазину серед помилок. За якими ознаками submitDecision відрізняє допустиме друге погодження в С2 від дубля в С3 та повторного рішення особи за BR-22?

   [lab3/seq-c2.puml](../../lab3/seq-c2.puml) · [lab3/seq-c3.puml](../../lab3/seq-c3.puml) · [lab4/spec.md](../../lab4/spec.md) · [lab1/spec.md](../../lab1/spec.md)

   **Відповідь:**

16. Хто читає поточний статус за останнім записом SWAP_STATUS_HISTORY з упорядкуванням за changed_at та id і відхиляє передчасні чи застарілі рішення? Як контракт UI розрізняє rejected із rejection_reason, cancelled із change_reason та список усіх конфліктів без створення заявки?

   [lab1/spec.md](../../lab1/spec.md) · [lab2/requirements.md](../../lab2/requirements.md) · [lab3/seq-c4.puml](../../lab3/seq-c4.puml) · [lab3/seq-c5.puml](../../lab3/seq-c5.puml) · [lab4/process.puml](../../lab4/process.puml)

   **Відповідь:**


## Час, повтори й транзакції

17. Через яку операцію UI автор виконує «Відкликати заявку» за FR-08? Хто перевіряє авторство й те, що заявка ще очікує остаточного рішення, та записує cancelled?

   [lab2/use-case.puml](../../lab2/use-case.puml) · [lab2/requirements.md](../../lab2/requirements.md) · [lab4/spec.md](../../lab4/spec.md)

   **Відповідь:**

18. Що запускає FR-09 без запиту користувача, звідки надходить найраніший start_time двох SHIFT і хто записує cancelled із причиною? Чи показувати механізм запуску окремим внутрішнім компонентом?

   [lab2/requirements.md](../../lab2/requirements.md) · [lab4/process.puml](../../lab4/process.puml) · [AGENTS.md](../../AGENTS.md)

   **Відповідь:**

19. Як узгодити одночасні відкликання, спрацювання часової межі й останнє рішення? Який компонент фіксує час надходження для повторної validateSwap, якщо рішення надійшло до start_time, а обробка завершилася пізніше?

   [lab2/requirements.md](../../lab2/requirements.md) · [lab4/process.puml](../../lab4/process.puml) · [lab3/spec.md](../../lab3/spec.md)

   **Відповідь:**

20. Як за FR-12 розпізнавати повтор непідтвердженого створення заявки або подання рішення? Хто передає й зберігає ознаку повтору та результат, якщо BR-14 допускає кілька відкритих заявок на одне призначення, а ER не містить ключа операції?

   [lab1/spec.md](../../lab1/spec.md) · [lab2/requirements.md](../../lab2/requirements.md) · [lab3/spec.md](../../lab3/spec.md)

   **Відповідь:**

21. У lab3 reassignShifts передує findIncompatibleOpenSwapRequests, у lab4 пошук і підготовка заміни йдуть паралельно. Який результат передає Scheduling до Swaps для пошуку за FR-10 і коли викликається запис заміни за FR-11?

   [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab4/process.puml](../../lab4/process.puml) · [lab2/requirements.md](../../lab2/requirements.md)

   **Відповідь:**

22. Які заявки перевіряються на несумісність — лише зі спільними призначеннями чи й з іншими конфліктами графіка? Хто визначає причину для кожної заявки та передає її до appendIncompatibleSwapStatusHistory, де в lab3 вказано лише cancelled? Які оновлення графіка запускають BR-15 поза обміном?

   [lab1/spec.md](../../lab1/spec.md) · [lab2/requirements.md](../../lab2/requirements.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab4/spec.md](../../lab4/spec.md)

   **Відповідь:**

23. SwapRequestService починає й завершує транзакцію. Через який інтерфейс він передає спільний контекст перевіркам і репозиторіям різних схем, щоб останнє рішення, історія, заміна призначень та скасування несумісних заявок збереглися або відкотилися разом? Як захищено два одночасні обміни зі спільним призначенням?

   [00-intent.md](00-intent.md) · [lab3/spec.md](../../lab3/spec.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab4/process.puml](../../lab4/process.puml)

   **Відповідь:**

24. Коли UI може вважати створення заявки або проміжне рішення підтвердженим за NFR-05? Хто забезпечує цілісність пов’язаних записів до останнього погодження, зокрема заявки, pending_employee і згоди автора, якщо в С1 для них не показано транзакції?

   [lab2/requirements.md](../../lab2/requirements.md) · [lab3/seq-c1.puml](../../lab3/seq-c1.puml) · [lab3/seq-c4.puml](../../lab3/seq-c4.puml)

   **Відповідь:**


## Графік та оновлення UI

25. Який HTTP-інтерфейс реалізує «Переглянути графік магазину» та вибір двох призначень до початку процесу? Хто має доступ до графіка й хто перевіряє це право для HTTP та підписки WebSocket, якщо FR-13 регулює лише заявку й історію рішень?

   [lab2/use-case.puml](../../lab2/use-case.puml) · [lab2/spec.md](../../lab2/spec.md) · [lab2/requirements.md](../../lab2/requirements.md) · [lab4/spec.md](../../lab4/spec.md)

   **Відповідь:**

26. Хто після успішного commitTransaction передає оновлення для обох магазинів у С3 і хто надає порт WebSocket? Чи UI отримує дані графіка, чи сигнал для повторного HTTP-запиту? Як він відновлює актуальний графік у межах 5 с за NFR-03, якщо пропустив оновлення?

   [00-intent.md](00-intent.md) · [lab3/seq-c3.puml](../../lab3/seq-c3.puml) · [lab2/requirements.md](../../lab2/requirements.md)

   **Відповідь:**


## Нотація та трасування

27. Для яких зв’язків показувати обидва кінці provided/required (lollipop і socket), а де достатньо стрілки залежності? Як назвати інтерфейси, згрупувати операції lab3 і прив’язати HTTP, WebSocket, SQL та OIDC до портів конкретних компонентів на одній читабельній діаграмі?

   [00-intent.md](00-intent.md) · [lab3/spec.md](../../lab3/spec.md) · [AGENTS.md](../../AGENTS.md)

   **Відповідь:**

28. Як позначати джерела компонентів і залежностей на діаграмі — короткі посилання біля елементів чи легенда? Яке трасування вважати достатнім для рішень із наміру без окремої доріжки або виклику в lab3–lab4, зокрема Staff, Identity Provider та WebSocket, і як відобразити NFR-01–NFR-05?

   [00-intent.md](00-intent.md) · [lab1/model.mmd](../../lab1/model.mmd) · [lab2/requirements.md](../../lab2/requirements.md) · [lab3/spec.md](../../lab3/spec.md) · [lab4/spec.md](../../lab4/spec.md)

   **Відповідь:**

