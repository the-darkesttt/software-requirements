Згенеруй діаграму компонентів завдання 5 строго за lab5/spec.md (критерії прийняття обов'язкові) і правилами з AGENTS.md. Деталі бери з моїх відповідей у lab5/ai/02-interview.md.

Файли:
- lab5/components.puml — PlantUML component diagram (skinparam componentStyle uml2);
- lab5/components.svg — рендер тим самим способом, що й у lab3/lab4.

Вимоги до нотації:
- межа системи — rectangle "ShiftManager"; Identity Provider поза нею зі стереотипом <<external>>;
- Backend — component з портами portin/portout на межі; модулі Swaps, Scheduling, Staff — package усередині Backend;
- інтерфейси між модулями й на портах — interface з -() (надає) і --( (потребує);
- усередині модулів — пунктирні стрілки ..> від того, хто залежить;
- шари в модулях стопкою згори донизу: controller, service, repository; у Staff місце контролера порожнє;
- для охайного лейауту задавай напрямки (-down-, -right-) і приховані зв'язки -[hidden]-.

Нічого не додавай понад spec.md та інтерв'ю. Якщо чогось бракує — не вигадуй, а запиши питання в кінці відповіді. spec.md не змінюй, комітів не роби.