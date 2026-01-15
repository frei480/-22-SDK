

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) > [Запрос к системе (Интерфейс ksRequestInfo) ](ksrequestinfo.md) > [RequestInfo - методы ](ksrequestinfo_methods.md) SetTakeObjectCallBack - Установить функцию обратной связи для подчиненного процесса | Scroll [ [ [ ](ksplacementparam.md "К следующему разделу")](ksrequestinfo_methods.md "На уровень выше")](ksrequestinfo_setcursortext.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo.md)

Синтаксис Automation:

BOOL SetTakeObjectCallBack(LPCTSTR methodName, VARIANT hInst, LPDISPATCH dispatchOCX);

Входные параметры:

| methodName | \- строка с именем функции обратной связи, |
| --- | --- |
| hInst | \- идентификатор приложения (dll), в котором реализована CallBack-функция, |
| dispatchOCX | \- указатель на интерфейc IDispatch, в котором реализована CallBack-функция. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Прототип CallBack-функции:

Синтаксис Automation (пример для Visual C):

BOOL WINAPI TakeObjectCallBack(LPDISPATCH _object);

Входной параметр:

| _object | \- указатель на интерфейс объекта [ksEntity](ksentity.md) для подпроцессов создания объектов, \- указатель на интерфейс сопряжения [ksMateConstraint](ksmateconstraint.md) для подпроцессов создания сопряжений. |
| --- | --- |
  
Синтаксис COM:

BOOL SetTakeProcessObject (USERTAKEOBJECTCALLBACKPROC callBack);

Входной параметр:

| callBack | \- адрес функции. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Тип функции обратной связи для подчиненного процесса

typedef BOOL (__stdcall * USERTAKEOBJECTCALLBACKPROC)(LPUNKNOWN);

Прототип CallBack-функции:

Синтаксис COM:

BOOL __stdcall SelectFilterProc (LPUNKNOWN _object );

Входной параметр:

| _object | \- указатель на интерфейс объекта [ksEntity](ksentity.md) для подпроцессов создания объектов, \- указатель на интерфейс сопряжения [ksMateConstraint](ksmateconstraint.md) для подпроцессов создания сопряжений. |
| --- | --- |
  
Примечание:

Функция вызывается при завершении подпроцесса создания\редактирования подчиненного объекта

HINSTANCE библиотеки нужно передать через VARIANT, как VT_I4 в Win32 и VT_I8 в x64.

Для правильного формирования _variant_t HINSTANCE нужно передавать через приведение к (LONG_PTR).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |