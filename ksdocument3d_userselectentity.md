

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) UserSelectEntity - Запустить процесс выбора объекта | Scroll [ [ [ ](ksdocument3d_userselectentityex.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_usergetplacementandentity.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH UserSelectEntity (LPDISPATCH defObject,

LPCTSTR methodName,

LPCTSTR prompt,

long hInstance,

LPDISPATCH dispatchOCX);

Входные параметры:

| defObject | \- указатель на объект по умолчанию, который будет подсвечен при запуске процесса, |
| --- | --- |
| methodName | \- название функции фильтрации или NULL, |
| prompt | \- строка подсказки или NULL, |
| hInstance | \- hInstance модуля, в котором находится функция фильтрации, |
| dispatchOCX | \- интерфейс, в котором находится функция фильтрации, если hInstance не доступен. |
  
Тип функции фильтрации:

bool WINAPI SELECTFILTERPROC (LPDISPATCH _entity)

Пользователь может указать процессу, подходит ему по каким-то соображениям присланный объект или нет. Если функция фильтрации возвращает TRUE, значит, объект подходит, и он будет подсвечен процессом.

Возвращаемое значение:

| указатель на интерфейс [ksEntity](ksentity.md) объекта, который выделили в процессе выбора | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае отказа. |
  
Синтаксис COM:

LPENTITY UserSelectEntity (LPENTITY defObject,

USERSELECTFILTERPROC methodName,

LPOLESTR prompt);

Входные параметры:

| defObject | \- указатель на объект по умолчанию, который будет подсвечен при запуске процесса, |
| --- | --- |
| methodName | \- название функции фильтрации или NULL, |
| prompt | \- строка приглашения или NULL. |
  
Тип функции фильтрации:

typedef BOOL (__stdcall * USERSELECTFILTERPROC)(LPENTITY);

Пользователь может указать процессу, подходит ему по каким-то соображениям присланный объект или нет. Если функция фильтрации возвращает TRUE, значит, объект подходит, и он будет подсвечен процессом.

Возвращаемое значение:

| указатель на интерфейс [IEntity](ksentity.md) объекта, который выделили в процессе выбора | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае отказа. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |