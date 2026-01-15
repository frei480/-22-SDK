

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetObjectByName - Получить компонент по имени | Scroll [ [ [ ](kspart_getobject3dnotify.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

LPDISPATCH GetObjectByName( BSTR name,

short objType,

BOOL testFullName,

BOOL testIgnoreCase );

Синтаксис COM:

LPUNKNOWN GetObjectByName( LPOLESTR name,

short objType,

BOOL testFullName,

BOOL testIgnoreCase );

Входные параметры:

| name | \- имя компонента, |
| --- | --- |
| objType | \- тип компонента, |
| testFullName | \- полное имя компонента: TRUE - использовать полное имя, FALSE - частичное совпадение, |
| testIgnoreCase | \- игнорировать регистр. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Примечания:

Объект - это вспомогательная информация, и визуально никак не отображается. Например, если создать болт как макро относительно какого-нибудь объекта (например отверстие - цилиндрическая поверхность), и запомнить это отверстие в макро болта, то при следующем редактирование можно получить сохранённый указатель на отверстие.

См. также: [IPart::SetObject](kspart_setobject.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |