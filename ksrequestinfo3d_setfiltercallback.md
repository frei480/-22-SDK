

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - методы ](ksrequestinfo3d_methods.md) SetFilterCallBack - Изменить имя (в Automation) или адрес (в COM) функции обратной связи для фильтрации объектов | Scroll [ [ [ ](ksrequestinfo3d_setfiltercallbackex.md "К следующему разделу")](ksrequestinfo3d_methods.md "На уровень выше")](irequestinfo_setdynamicfiltering.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Синтаксис Automation:

BOOL SetFilterCallBack (BSTR methodName,

long hInst,

LPDISPATCH dispatchOCX);

Входные параметры:

| methodName | \- имя функции, |
| --- | --- |
| hInst | \- HINSTANCE модуля, в котором находится функция, |
| dispatchOCX | \- интерфейс, в котором находится функция. |
  
Синтаксис COM:

BOOL SetFilterCallBack (USERSELECTFILTERPROC callBack);

Входной параметр:

| callBack | \- адрес функции. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Тип функции обратной связи для фильтрации объекта (функции-«фильтра»)

typedef BOOL (__stdcall * USERSELECTFILTERPROC)(LPENTITY);

Прототип FilterCallBack-функции:

Синтаксис Automation (пример для Visual C):

BOOL WINAPI SELECTFILTERPROC (LPDISPATCH _entity);

Синтаксис COM:

BOOL __stdcall SelectFilterProc (LPENTITY entity);

Входной параметр:

| entity | \- указатель на интерфейс текущего элемента или объекта [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- объект будет подсвечен. |
| --- | --- |
  
В данной функции можно отобрать интересующие пользователя элементы или объекты. Функция вызывается при изменении положения курсора, если курсор находится рядом с элементом или объектом модели.

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64.

Рекомендуется использовать функцию [ksRequestInfo3D::SetFilterCallBackEx](ksrequestinfo3d_setfiltercallbackex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |