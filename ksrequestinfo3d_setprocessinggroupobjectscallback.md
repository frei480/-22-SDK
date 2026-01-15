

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - методы ](ksrequestinfo3d_methods.md) SetProcessingGroupObjectsCallBack - Установить имя (в Automation) или адрес (в COM) функции обратной связи для обработки объектов, пришедших при селектировании рамкой | Scroll [ [ [ ](irequestinfo_setprocessparam.md "К следующему разделу")](ksrequestinfo3d_methods.md "На уровень выше")](ksrequestinfo3d_setobjectsfilter3d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Синтаксис Automation :

BOOL SetProcessingGroupObjectsCallBack(BSTR methodName, VARIANT hInst, LPDISPATCH dispatchOCX);

Входные параметры:

| methodName | \- имя функции, |
| --- | --- |
| hInst | \- HINSTANCE модуля, в котором находится функция, |
| dispatchOCX | \- интерфейс, в котором находится функция. |
  
Синтаксис COM :

BOOL SetProcessingGroupObjectsCallBack(void* callBack);

Входной параметр:

| callBack | \- адрес функции. |
| --- | --- |
  
Возвращаемое значение

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Прототип CallBack-функции:

Синтаксис Automation (пример для Visual C):

BOOL WINAPI USERPROCESSINGGROUPOBJECTS( VARIANT * Objects, long selectionType );

Синтаксис COM:

BOOL __stdcall USERPROCESSINGGROUPOBJECTS( VARIANT * Objects, long selectionType );

Входные параметры:

| Objects | \- список объектов массив SafeArray тип VT_ARRAY | VT_DISPATCH в автоматизации; VT_ARRAY | VT_UNKNOWN в COM. |
| --- | --- |
| selectionType | \- Тип селектирования из перечисления. |
  
Возвращаемое значение

|  | \- не используется. |
| --- | --- |
  
Примечание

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