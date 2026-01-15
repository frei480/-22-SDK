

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


| [API интерфейсов. Версия 7](applicate.md) > [Дерево СЧИ ](ct1473974.md) > [Интерфейс IProductDataManager ](iproductdatamanager.md) > [IProductDataManager - свойства ](iproductdatamanager_propers.md) ObjectAttachedDocuments - Список подключенных к объекту документов | Scroll [ [ [ ](iproductdatamanager_objectmetaproductinfo.md "К следующему разделу")](iproductdatamanager_propers.md "На уровень выше")](iproductdatamanager_metaproductinfo.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iproductdatamanager.md)

Тип данных: VARIANT

Синтаксис Automation:

| ObjectAttachedDocuments = Object.ObjectAttachedDocuments( PropObject ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ObjectAttachedDocuments( PropObject ) = ObjectAttachedDocuments | Установить свойство ([* ](1.md)) |
| ObjectAttachedDocuments = Object.GetObjectAttachedDocuments( PropObject ) | Получить свойство ([**](2.md)) |
| Object.SetObjectAttachedDocuments( PropObject, ObjectAttachedDocuments ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ObjectAttachedDocuments( PropObject, &ObjectAttachedDocuments ) | Получить свойство |
| --- | --- |
| Object.put_ObjectAttachedDocuments( PropObject, ObjectAttachedDocuments ) | Установить свойство |
  
Входные параметры:

| IPropertyKeeper * PropObject | \- указатель на объект СЧИ. |
| --- | --- |
  
Примечание:

Свойство возвращает переменную типа VARIANT на безопасный массив имен файлов, связанных с объектом СЧИ SAFEARRAY (VT_ARRAY | VT_BSTR).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |