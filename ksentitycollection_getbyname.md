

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Массив объектов модели(Интерфейсы ksEntityCollection и IEntityCollection) ](ksentitycollection.md) > [ksEntityCollection - методы ](ksentitycollection_methods.md) GetByName - Получить указатель на интерфейс объекта в массиве по имени | Scroll [ [ [ ](ksentitycollection_getcount.md "К следующему разделу")](ksentitycollection_methods.md "На уровень выше")](ksentitycollection_getbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksentitycollection.md)

Синтаксис Automation:

LPDISPATCH GetByName (BSTR name,

BOOL testFullName,

BOOL testIgnoreCase);

Синтаксис COM:

LPENTITY GetByName (LPOLESTR name,

BOOL testFullName,

BOOL testIgnoreCase);

Входные параметры:

| name | \- имя объекта, |
| --- | --- |
| testFullName | \- признак полного имени: TRUE - name - полное имя, FALSE - имя name может быть частью полного имени, |
| testIgnoreCase | \- признак игнорирования регистра символов: TRUE - игнорировать регистр, FALSE - учитывать регистр. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |