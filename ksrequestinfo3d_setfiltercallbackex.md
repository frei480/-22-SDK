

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - методы ](ksrequestinfo3d_methods.md) SetFilterCallBackEx - Установить функцию обратной связи для фильтрации объектов | Scroll [ [ [ ](irequestinfo_setmenuid.md "К следующему разделу")](ksrequestinfo3d_methods.md "На уровень выше")](ksrequestinfo3d_setfiltercallback.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Синтаксис Automation:

BOOL SetFilterCallBackEx(LPCTSTR methodName, VARIANT hInst, LPDISPATCH dispatchOCX);

Входные параметры:

| methodName | \- строка с именем функции обратной связи, |
| --- | --- |
| hInst | \- идентификатор приложения (dll), в котором реализована CallBack-функция, |
| dispatchOCX | \- указатель на интерфейc IDispatch, в котором реализована CallBack-функция. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Аналог функции в COM, см. [IRequestInfo3D::SetFilterCallBack](ksrequestinfo3d_setfiltercallback.md).

Прототип FilterCallBack-функции:

Синтаксис Automation (пример для Visual C):

BOOL WINAPI SELECTFILTERPROC (LPDISPATCH _entity);

Входной параметр:

| entity | \- указатель на интерфейс текущего элемента или объекта [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Примечание:

В данной функции можно отобрать интересующие пользователя элементы или объекты. Функция вызывается при изменении положения курсора, если курсор находится рядом с элементом или объектом модели.

HINSTANCE библиотеки нужно передать через VARIANT, как VT_I4 в Win32 и VT_I8 в x64.

Для правильного формирования _variant_t HINSTANCE нужно передавать через приведение к (LONG_PTR).

В библиотеках, использующих автоматизацию, рекомендуется использовать данную функцию вместо [ksRequestInfo3D::SetFilterCallBack](ksrequestinfo3d_setfiltercallback.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |