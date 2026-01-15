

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - методы ](ksrequestinfo3d_methods.md) SetCallBack - Изменить имя (в Automation) или адрес (в COM) функции обратной связи процесса | Scroll [ [ [ ](ksrequestinfo3d_setcallbackex.md "К следующему разделу")](ksrequestinfo3d_methods.md "На уровень выше")](irequestinfo_gettitle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Синтаксис Automation:

BOOL SetCallBack (BSTR methodName,

long hInst,

LPDISPATCH dispatchOCX);

Входные параметры:

| methodName | \- имя функции, |
| --- | --- |
| hInst | \- HINSTANCE модуля, в котором находится функция, |
| dispatchOCX | \- интерфейс, в котором находится функция. |
  
Синтаксис COM:

BOOL SetCallBack (USERSELECTCALLBACKPROC callBack);

Входной параметр:

| callBack | \- адрес функции. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Тип функции обратной связи для выбора объекта:

typedef int (__stdcall * USERSELECTCALLBACKPROC)(LPENTITY, LPREQUESTINFO);

Прототип CallBack-функции:

Синтаксис Automation (пример для Visual C):

int WINAPI SELECTCALLBACKPROC (LPDISPATCH entity,

LPDISPATCH info);

Синтаксис COM:

int __stdcall SelectCallBackProc (LPENTITY entity, LPREQUESTINFO info);

Входные параметры:

| entity | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md), |
| --- | --- |
| info | \- указатель на интерфейс [kIsRequestInfo3D](ksrequestinfo3d.md) или [IRequestInfo](ksrequestinfo3d.md). |
  
Функция вызывается по нажатию кнопки мыши на подсвеченном объекте.

Получить доступ к массиву объектов, указываемых в процессе, можно вызовом метода [GetEntityCollection](ksrequestinfo3d_getentitycollection.md) у параметра info.

Если входной параметр entity равен 0, то в процессе была указана точка и рекомендуется заполнить массив нулевыми указателями.

Если entity не равен 0, то при необходимости можно добавить данный объект в массив.

CallBack-функция должна вернуть 1, если содержимое массива выбранных элементов было изменено (в этом случае будет обновлена подсветка выбранных объектов в модели), и 0, если массив не изменился (в модели никаких изменений не произойдет).

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64.Рекомендуется использовать функцию [ksRequestInfo3D::SetCallBackEx.](ksrequestinfo3d_setcallbackex.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |