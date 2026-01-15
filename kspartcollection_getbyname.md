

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Массив компонентов сборки (Интерфейсы ksPartCollection и IPartCollection) ](kspartcollection.md) > [ksPartCollection - методы ](kspartcollection_methods.md) GetByName - Получить указатель на интерфейс компонента по имени | Scroll [ [ [ ](kspartcollection_getcount.md "К следующему разделу")](kspartcollection_methods.md "На уровень выше")](kspartcollection_getbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspartcollection.md)

Синтаксис Automation:

LPDISPATCH GetByName (BSTR name,

BOOL testFullName,

BOOL testIgnoreCase);

Синтаксис COM:

LPPART GetByName (LPOLESTR name,

BOOL testFullName,

BOOL testIgnoreCase);

Входные параметры:

| name | \- имя объекта, |
| --- | --- |
| testFullName | \- признак полного имени (TRUE - полное имя), |
| testIgnoreCase | \- признак учета регистра: TRUE - игнорировать регистр, FALSE - учитывать регистр. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс компонента [ksPart](kspart.md) или [IPart](kspart.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |