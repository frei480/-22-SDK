

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) UserSelectEntityEx - Запустить процесс выбора объекта (позволяет использовать Панель свойств) | Scroll [ [ [ ](ksdocument3d_userselectentityex2.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_userselectentity.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH UserSelectEntityEx( LPDISPATCH filterObject,

BSTR methodName,

BSTR prompt,

long hInst,

LPDISPATCH val,

LPUNKNOWN processParam );

Входные параметры:

| filterObject | \- указатель на объект по умолчанию, который будет подсвечен при запуске процесса, |
| --- | --- |
| methodName | \- название функции фильтрации или NULL, |
| prompt | \- строка подсказки или NULL, |
| hInst | \- hInstance модуля, в котором находится функция фильтрации, |
| val | \- интерфейс, в котором находится функция фильтрации, если hInstance не доступен, |
| processParam | \- Параметры процесса [IProcessParam](iprocessparam.md). |
  
Тип функции фильтрации:

bool WINAPI SELECTFILTERPROC (LPDISPATCH _entity)

Пользователь может указать процессу, подходит ему по каким-то соображениям присланный объект или нет. Если функция фильтрации возвращает TRUE, значит, объект подходит, и он будет подсвечен процессом.

Возвращаемое значение:

| указатель на интерфейс [ksEntity](ksentity.md) объекта, который выделили в процессе выбора | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае отказа. |
  
Синтаксис COM:

LPENTITY UserSelectEntityEx(LPENTITY defSelectObject,

void* fnFilter,

LPOLESTR prompt,

LPUNKNOWN processParam );

Входные параметры:

| defSelectObject | \- указатель на объект по умолчанию, который будет подсвечен при запуске процесса, |
| --- | --- |
| fnFilter | \- название функции фильтрации или NULL, |
| prompt | \- строка приглашения или NULL, |
| processParam | \- Параметры процесса [IProcessParam](iprocessparam.md). |
  
Тип функции фильтрации:

typedef BOOL (__stdcall * USERSELECTFILTERPROC)(LPENTITY);

Пользователь может указать процессу, подходит ему по каким-то соображениям присланный объект или нет. Если функция фильтрации возвращает TRUE, значит, объект подходит, и он будет подсвечен процессом.

Возвращаемое значение:

| указатель на интерфейс [IEntity](ksentity.md) объекта, который выделили в процессе выбора | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае отказа. |
  
Примечание:

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64.

Рекомендуется использовать функцию [ksDocument3D::UserSelectEntityEx2.](ksdocument3d_userselectentityex2.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |